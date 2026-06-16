---
name: nexflux-mcu-emulation
description: |
  Panduan arsitektur dan implementasi untuk NexFluX — platform simulasi elektronik & mikrokontroler berbasis browser (kompetitor Wokwi/Cirkit Designer). 
  
  Gunakan skill ini SELALU ketika user membahas topik berikut dalam konteks NexFluX:
  - Emulasi AVR (ATmega328P/Arduino) atau ESP32 di WebAssembly
  - Implementasi simulation engine, event queue, atau digital logic
  - Kompilasi kode C++/Arduino ke binary hex di backend Go
  - Integrasi antara PixiJS canvas, Web Workers, dan emulator Wasm
  - Arsitektur memory map, register file, interrupt handling MCU
  - Pipeline: user upload sketch → compile → hex → load wasm → simulate
  - Debugging performa emulasi (cycle accuracy, timing, UART output)
  - Perbandingan pendekatan teknis dengan Wokwi / Cirkit Designer / TinkerCAD
  
  Skill ini adalah knowledge base living document untuk seluruh tim NexFluX.
---

# NexFluX — MCU Emulation Layer

> Stack: **React + TypeScript + PixiJS** (frontend) · **Go** (backend compiler service) · **WebAssembly** (emulator core)

---

## Filosofi Arsitektur

NexFluX memisahkan concern menjadi 3 zona yang tidak boleh saling blokir:

```
┌─────────────────────────────────────────────────────┐
│  BROWSER MAIN THREAD                                │
│  React UI + PixiJS Canvas                          │
│  (render komponen, kabel, UI controls)             │
└───────────────┬─────────────────────────────────────┘
                │ postMessage (non-blocking)
┌───────────────▼─────────────────────────────────────┐
│  WEB WORKER (SimulationWorker)                      │
│  Simulation Engine (TypeScript)                    │
│  ↕ calls                                           │
│  AVR/ESP32 Emulator (.wasm module)                 │
│  Event Queue · Pin State · Peripheral Registry     │
└───────────────┬─────────────────────────────────────┘
                │ HTTP/WebSocket
┌───────────────▼─────────────────────────────────────┐
│  BACKEND — Go                                       │
│  Compiler Service (avr-gcc / xtensa-esp32-elf-gcc) │
│  Returns: { hex: string, elf: string, errors: [] } │
└─────────────────────────────────────────────────────┘
```

**Aturan keras:**
- Emulator WASM **hanya** boleh dipanggil dari Web Worker, bukan main thread
- Main thread **hanya** menerima state updates via postMessage
- Backend Go bersifat **stateless** — tidak menyimpan session compile

---

## 1. MCU Emulator Core (WebAssembly)

### Pilihan Pendekatan

| Pendekatan | Pro | Con | Rekomendasi NexFluX |
|---|---|---|---|
| **Port avr8js ke Wasm** | AVR paling mature, MIT license | Hanya AVR | ✅ Phase 1 (Arduino) |
| **Tulis emulator Rust → Wasm** | Full control, bisa AVR + ESP32 | Engineering months | ✅ Phase 2 (ESP32) |
| **Pakai simavr via Emscripten** | Battle-tested, cycle-accurate | C codebase besar | ❌ Terlalu berat untuk browser |

**Decision: Phase 1 gunakan `avr8js` sebagai referensi + port ke Wasm module sendiri.**

### Memory Map AVR (ATmega328P)

```
Flash Program Memory: 0x0000 – 0x7FFF (32KB)
  ├── Interrupt Vector Table: 0x0000 – 0x0033 (26 vectors × 2 bytes)
  ├── .text section (compiled sketch)
  └── .data section init values

SRAM: 0x0100 – 0x08FF (2KB usable)
  ├── Register File: 0x0000 – 0x001F (R0–R31, mapped)
  ├── I/O Registers: 0x0020 – 0x005F
  ├── Extended I/O: 0x0060 – 0x00FF
  └── SRAM Data: 0x0100 – 0x08FF

EEPROM: 0x0000 – 0x03FF (1KB, via dedicated address space)
```

### Core Emulator Interface (TypeScript ↔ Wasm)

```typescript
// nexflux/worker/emulator-bridge.ts

export interface AVREmulatorWasm {
  // Lifecycle
  init(flashSize: number, sramSize: number): void;
  loadHex(hexString: string): boolean;
  reset(): void;

  // Clock execution
  runCycles(cycles: number): void;        // jalankan N clock cycles
  getCycleCount(): bigint;                // total cycles sejak reset
  
  // Pin I/O — dipanggil oleh SimulationEngine
  setPin(port: AVRPort, pin: number, value: PinState): void;
  getPin(port: AVRPort, pin: number): PinState;
  
  // Peripheral callbacks (dipanggil emulator → TS)
  onUARTByte: (byte: number) => void;     // Serial.print output
  onSPITransfer: (byte: number) => number;
  onI2CData: (addr: number, data: Uint8Array) => void;
  
  // Debug
  getRegister(index: number): number;    // R0–R31
  getSP(): number;
  getPC(): number;
  getSREG(): number;
}

export type AVRPort = 'B' | 'C' | 'D';
export type PinState = 0 | 1 | 'Z'; // Low, High, High-Impedance (floating)
```

### Clock Scheduling (Simulation Loop)

```typescript
// nexflux/worker/simulation-loop.ts
// Berjalan di dalam Web Worker

const TARGET_FREQ_HZ = 16_000_000; // 16 MHz untuk Arduino Uno
const BATCH_CYCLES = 10_000;       // jalankan 10K cycles per tick
const TICK_MS = (BATCH_CYCLES / TARGET_FREQ_HZ) * 1000; // ~0.625ms

let simulationHandle: ReturnType<typeof setTimeout>;

function startSimulation(emulator: AVREmulatorWasm) {
  const tick = () => {
    emulator.runCycles(BATCH_CYCLES);
    processEventQueue();           // drain event queue setelah tiap batch
    reportStateToMainThread();     // kirim pin states ke UI
    simulationHandle = setTimeout(tick, TICK_MS);
  };
  tick();
}

function stopSimulation() {
  clearTimeout(simulationHandle);
}
```

> ⚠️ **Jangan gunakan `setInterval`** — setTimeout lebih toleran terhadap tab yang di-background. Untuk presisi lebih tinggi di Phase 2, pertimbangkan `SharedArrayBuffer` + Atomics.

---

## 2. Event Queue & Digital Logic Engine

Ini bukan discrete event simulation penuh (seperti SPICE), melainkan **pin-change propagation** — cukup untuk digital logic.

```typescript
// nexflux/worker/event-queue.ts

interface PinChangeEvent {
  timestamp: bigint;       // dalam cycles (bukan ms)
  componentId: string;
  pinId: string;
  newState: PinState;
}

class EventQueue {
  private queue: PinChangeEvent[] = [];

  enqueue(event: PinChangeEvent) {
    // Insert sorted by timestamp
    const idx = this.queue.findIndex(e => e.timestamp > event.timestamp);
    idx === -1
      ? this.queue.push(event)
      : this.queue.splice(idx, 0, event);
  }

  drainUpTo(currentCycle: bigint): PinChangeEvent[] {
    const ready: PinChangeEvent[] = [];
    while (this.queue.length && this.queue[0].timestamp <= currentCycle) {
      ready.push(this.queue.shift()!);
    }
    return ready;
  }
}
```

**Flow ketika pin berubah:**
1. Emulator Wasm mengeksekusi instruksi yang toggle pin PB5 (LED_BUILTIN)
2. Emulator callback → TypeScript `onPinChange(port='B', pin=5, state=1)`
3. TypeScript cari semua komponen yang terhubung ke net ini via **NetList**
4. Enqueue `PinChangeEvent` ke EventQueue dengan timestamp = `currentCycle + propagationDelay`
5. Saat event di-drain, update komponen target dan kirim ke PixiJS via postMessage

---

## 3. NetList — Graph Koneksi Komponen

Rangkaian = directed graph. Node = pin komponen, Edge = wire/net.

```typescript
// nexflux/worker/netlist.ts

interface Net {
  id: string;
  pins: NetPin[];   // semua pin yang terhubung ke net ini
}

interface NetPin {
  componentId: string;
  pinName: string;    // "PB5", "GND", "VCC", "A0", etc.
  direction: 'input' | 'output' | 'bidirectional';
}

class NetList {
  private nets: Map<string, Net> = new Map();
  private pinToNet: Map<string, string> = new Map(); // "comp:pin" → netId

  // Dipanggil saat user menggambar kabel di canvas
  connect(fromCompId: string, fromPin: string, toCompId: string, toPin: string) {
    const key1 = `${fromCompId}:${fromPin}`;
    const key2 = `${toCompId}:${toPin}`;
    // Merge nets jika salah satu sudah ada, atau buat net baru
    // ... (union-find pattern cocok di sini)
  }

  // Dipanggil event queue untuk propagasi
  getConnectedPins(compId: string, pinName: string): NetPin[] {
    const netId = this.pinToNet.get(`${compId}:${pinName}`);
    if (!netId) return [];
    return this.nets.get(netId)!.pins.filter(
      p => !(p.componentId === compId && p.pinName === pinName)
    );
  }
}
```

> 📖 Lihat `references/netlist-algorithms.md` untuk detail Union-Find implementation dan short-circuit detection.

---

## 4. Backend Go — Compiler Service

### API Contract

```
POST /api/v1/compile
Content-Type: application/json

Request:
{
  "target": "avr-atmega328p" | "esp32" | "esp32s3",
  "source": "void setup() { ... } void loop() { ... }",
  "libraries": ["FastLED@3.6.0", "Servo"]
}

Response 200:
{
  "hex": "... Intel HEX format string ...",
  "elf_url": "https://cdn.nexflux.io/builds/{build_id}.elf",  // untuk debug symbols
  "warnings": [],
  "compile_time_ms": 1240
}

Response 422:
{
  "errors": [
    { "line": 5, "col": 10, "message": "expected ';' before '}'" }
  ]
}
```

### Go Implementation Pattern

```go
// internal/compiler/avr.go

type CompileRequest struct {
    Target    string   `json:"target"`
    Source    string   `json:"source"`
    Libraries []string `json:"libraries"`
}

type CompileResult struct {
    Hex           string        `json:"hex,omitempty"`
    ElfURL        string        `json:"elf_url,omitempty"`
    Warnings      []Diagnostic  `json:"warnings"`
    CompileTimeMs int64         `json:"compile_time_ms"`
}

func (c *AVRCompiler) Compile(ctx context.Context, req CompileRequest) (*CompileResult, error) {
    // 1. Buat temp directory terisolasi per request
    workDir, _ := os.MkdirTemp("", "nexflux-build-*")
    defer os.RemoveAll(workDir)

    // 2. Tulis source ke file
    sketchPath := filepath.Join(workDir, "sketch.ino")
    os.WriteFile(sketchPath, []byte(req.Source), 0644)

    // 3. Resolve & copy libraries yang dibutuhkan
    c.libraryManager.Resolve(req.Libraries, workDir)

    // 4. Jalankan avr-gcc dengan timeout dari context
    cmd := exec.CommandContext(ctx,
        "avr-gcc",
        "-mmcu=atmega328p", "-DF_CPU=16000000UL",
        "-Os", "-std=c++17",
        "-I", workDir,
        sketchPath, "-o", filepath.Join(workDir, "sketch.elf"),
    )

    var stderr bytes.Buffer
    cmd.Stderr = &stderr

    start := time.Now()
    if err := cmd.Run(); err != nil {
        // Parse stderr jadi []Diagnostic
        return nil, c.parseErrors(stderr.String())
    }

    // 5. objcopy → .hex
    hexPath := filepath.Join(workDir, "sketch.hex")
    exec.Command("avr-objcopy", "-O", "ihex", "-R", ".eeprom",
        filepath.Join(workDir, "sketch.elf"), hexPath).Run()

    hexBytes, _ := os.ReadFile(hexPath)
    return &CompileResult{
        Hex:           string(hexBytes),
        CompileTimeMs: time.Since(start).Milliseconds(),
    }, nil
}
```

### Keamanan Compile Service

```
WAJIB diimplementasi sebelum launch:
├── Timeout: context.WithTimeout(ctx, 30*time.Second) per compile
├── Resource limit: ulimit -v 512000 (512MB RAM max per proses avr-gcc)
├── Filesystem isolation: hanya bisa tulis ke /tmp/nexflux-build-*
├── Network isolation: compile container tidak boleh akses internet
└── Rate limiting: max 5 concurrent compiles per user (Redis counter)
```

---

## 5. Komunikasi Worker ↔ Main Thread

```typescript
// Protocol pesan antara SimulationWorker dan UI

// Main Thread → Worker
type WorkerCommand =
  | { type: 'LOAD_HEX'; hex: string }
  | { type: 'START_SIMULATION' }
  | { type: 'STOP_SIMULATION' }
  | { type: 'RESET' }
  | { type: 'SET_PIN'; componentId: string; pinName: string; state: PinState }
  | { type: 'UPDATE_NETLIST'; netlist: SerializedNetList };

// Worker → Main Thread (batched setiap ~16ms untuk 60fps)
type WorkerEvent =
  | { type: 'PIN_STATES'; states: Record<string, PinState>; cycleCount: bigint }
  | { type: 'UART_OUTPUT'; data: string }
  | { type: 'SIMULATION_ERROR'; message: string }
  | { type: 'BREAKPOINT_HIT'; pc: number };
```

**Batching update ke PixiJS:**
```typescript
// Di main thread — jangan update PixiJS setiap pesan Worker
let pendingUpdate: WorkerEvent | null = null;

worker.onmessage = (e: MessageEvent<WorkerEvent>) => {
  if (e.data.type === 'PIN_STATES') {
    pendingUpdate = e.data; // overwrite, ambil yang terbaru saja
  }
};

// Di requestAnimationFrame loop PixiJS
app.ticker.add(() => {
  if (pendingUpdate) {
    updateComponentVisuals(pendingUpdate.states);
    pendingUpdate = null;
  }
});
```

---

## 6. Peripheral Registry

Setiap peripheral (UART, SPI, I2C, Timer, ADC) adalah class terpisah yang mendaftar ke emulator.

```typescript
// nexflux/worker/peripherals/uart.ts

export class UARTPeripheral {
  private buffer: string = '';
  
  constructor(private emulator: AVREmulatorWasm) {
    // Register callback ke emulator
    emulator.onUARTByte = (byte: number) => {
      this.buffer += String.fromCharCode(byte);
      if (byte === 0x0A) { // newline
        this.flushToSerialMonitor(this.buffer);
        this.buffer = '';
      }
    };
  }

  private flushToSerialMonitor(line: string) {
    self.postMessage({ type: 'UART_OUTPUT', data: line });
  }
  
  // Dipanggil dari UI ketika user ketik di Serial Monitor
  sendByte(byte: number) {
    this.emulator.setPin('D', 0, byte as any); // RX pin
  }
}
```

> 📖 Peripheral lain (SPI, I2C, PWM, Timer1/2) → lihat `references/peripherals.md`

---

## 7. Roadmap Phase & Decision Log

### Phase 1 — Arduino Uno (MVP)
- [ ] AVR emulator Wasm (port dari avr8js atau implementasi sendiri di Rust)
- [ ] Compiler service Go + avr-gcc di Docker
- [ ] Peripheral: UART, GPIO digital, PWM (Timer0/1/2)
- [ ] Komponen: LED, Resistor, Push Button, Buzzer
- [ ] Serial Monitor UI
- [ ] Web Worker integration + PixiJS pin state visualization

### Phase 2 — ESP32
- [ ] Emulator Xtensa LX6 di Wasm (lebih kompleks — dual core)
- [ ] Compiler: xtensa-esp32-elf-gcc + arduino-esp32 framework
- [ ] Peripheral: WiFi stub (simulate responses), BLE stub
- [ ] Komponen: OLED SSD1306, DHT22, Servo

### Phase 3 — Platform
- [ ] Multi-user collaboration (CRDT untuk netlist)
- [ ] Snapshot & share circuit URL
- [ ] Embedded mode (iframe untuk konten edukasi)
- [ ] Marketplace komponen (community-built)

### Decision Log
| Tanggal | Keputusan | Alasan |
|---|---|---|
| 2025-06 | PixiJS bukan Konva.js | Performance WebGL untuk 200+ komponen |
| 2025-06 | Backend Go bukan Node.js | Concurrency model lebih cocok untuk compile jobs |
| 2025-06 | avr8js sebagai referensi Phase 1 | MIT license, JS-native, bisa dipelajari internals-nya |

---

## 8. Referensi & Bacaan Lanjut

- `references/netlist-algorithms.md` — Union-Find, short circuit detection, net merging
- `references/peripherals.md` — Implementasi detail UART, SPI, I2C, ADC, Timer
- `references/avr-instruction-set.md` — Cheatsheet 135 instruksi AVR yang perlu diemulasi
- `references/wasm-build-pipeline.md` — Cara compile Rust → Wasm, binding TypeScript, size optimization
- `references/esp32-architecture.md` — Dual-core Xtensa LX6, FreeRTOS, memory map ESP32

### Sumber Eksternal Penting
- [avr8js source](https://github.com/wokwi/avr8js) — Wokwi's AVR emulator (MIT)
- [Intel HEX format spec](https://en.wikipedia.org/wiki/Intel_HEX)
- [AVR Instruction Set Manual](https://ww1.microchip.com/downloads/en/devicedoc/atmel-0856-avr-instruction-set-manual.pdf)
- [ESP-IDF Technical Reference](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/index.html)
