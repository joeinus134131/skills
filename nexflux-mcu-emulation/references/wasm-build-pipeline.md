# WebAssembly Build Pipeline — NexFluX Reference

## Opsi: Rust → Wasm (Rekomendasi untuk Phase 2)

### Setup Project

```bash
# Install toolchain
rustup target add wasm32-unknown-unknown
cargo install wasm-pack wasm-bindgen-cli

# Buat project emulator
cargo new --lib nexflux-avr-emulator
cd nexflux-avr-emulator
```

```toml
# Cargo.toml
[lib]
crate-type = ["cdylib"]

[dependencies]
wasm-bindgen = "0.2"
js-sys = "0.3"

[profile.release]
opt-level = "z"      # optimize for size
lto = true
panic = "abort"      # tidak perlu unwind di Wasm
```

### Contoh Binding

```rust
// src/lib.rs
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub struct AVREmulator {
    flash: Vec<u8>,
    sram: Vec<u8>,
    registers: [u8; 32],
    pc: u32,
    sp: u16,
    sreg: u8,
    cycle_count: u64,
}

#[wasm_bindgen]
impl AVREmulator {
    #[wasm_bindgen(constructor)]
    pub fn new() -> Self {
        AVREmulator {
            flash: vec![0u8; 32 * 1024],      // 32KB flash
            sram: vec![0u8; 2 * 1024 + 256],  // 2KB + I/O space
            registers: [0u8; 32],
            pc: 0,
            sp: 0x08FF, // Stack top
            sreg: 0,
            cycle_count: 0,
        }
    }

    pub fn load_hex(&mut self, hex: &str) -> bool {
        // Parse Intel HEX format dan isi flash
        parse_intel_hex(hex, &mut self.flash)
    }
    
    pub fn run_cycles(&mut self, count: u32) {
        for _ in 0..count {
            self.execute_one_instruction();
            self.cycle_count += 1;
        }
    }

    pub fn get_cycle_count(&self) -> u64 {
        self.cycle_count
    }

    pub fn get_pin(&self, port: u8, pin: u8) -> u8 {
        let port_addr = match port {
            b'B' => 0x23, // PINB address in I/O space (offset 0x20)
            b'C' => 0x26,
            b'D' => 0x29,
            _ => return 0,
        };
        (self.sram[port_addr as usize] >> pin) & 1
    }
    
    fn execute_one_instruction(&mut self) {
        let opcode = self.fetch_word();
        // ... decode & execute 131 AVR instructions
    }
    
    fn fetch_word(&mut self) -> u16 {
        let lo = self.flash[self.pc as usize] as u16;
        let hi = self.flash[(self.pc + 1) as usize] as u16;
        self.pc += 2;
        (hi << 8) | lo
    }
}
```

### Build & Bundle

```bash
# Build Wasm
wasm-pack build --target web --release

# Output: pkg/
# ├── nexflux_avr_emulator.js      (JS glue code)
# ├── nexflux_avr_emulator_bg.wasm (binary)
# └── nexflux_avr_emulator.d.ts    (TypeScript types)
```

### Load di Web Worker

```typescript
// nexflux/worker/simulation-worker.ts

import init, { AVREmulator } from '../wasm/nexflux_avr_emulator.js';

let emulator: AVREmulator;

self.onmessage = async (e: MessageEvent) => {
  const { type, payload } = e.data;
  
  switch (type) {
    case 'INIT':
      await init(); // load .wasm file
      emulator = new AVREmulator();
      self.postMessage({ type: 'READY' });
      break;
      
    case 'LOAD_HEX':
      const success = emulator.load_hex(payload.hex);
      self.postMessage({ type: 'HEX_LOADED', success });
      break;
      
    case 'START_SIMULATION':
      startSimulationLoop();
      break;
  }
};
```

## Opsi: C/C++ → Wasm via Emscripten (Phase 1 quick start)

Untuk wrap avr8js atau port existing C emulator:

```bash
# Install Emscripten
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk && ./emsdk install latest && ./emsdk activate latest
source emsdk_env.sh

# Compile
emcc avr_emulator.c -o avr_emulator.js \
  -O3 \
  -s WASM=1 \
  -s EXPORTED_FUNCTIONS='["_init","_run_cycles","_get_pin","_set_pin"]' \
  -s EXPORTED_RUNTIME_METHODS='["ccall","cwrap"]' \
  -s ALLOW_MEMORY_GROWTH=1 \
  -s ENVIRONMENT='worker'  # Hanya untuk Web Worker
```

## Size Optimization

Target: Wasm file < 500KB untuk fast initial load.

```bash
# Install wasm-opt (dari binaryen)
brew install binaryen

# Optimize setelah build
wasm-opt -O3 -o output_opt.wasm output.wasm

# Check size
ls -lh *.wasm
```

Teknik lain:
- Matikan debug symbols di release build
- Gunakan `wee_alloc` sebagai allocator di Rust (lebih kecil dari default)
- Lazy load Wasm — jangan block initial render

## Intel HEX Parser (TypeScript)

Untuk validate hex output dari compiler sebelum dikirim ke Wasm:

```typescript
export function parseIntelHex(hexString: string): Uint8Array {
  const flash = new Uint8Array(32 * 1024).fill(0xFF); // 0xFF = erased flash
  
  for (const line of hexString.split('\n')) {
    if (!line.startsWith(':')) continue;
    
    const byteCount  = parseInt(line.slice(1, 3), 16);
    const address    = parseInt(line.slice(3, 7), 16);
    const recordType = parseInt(line.slice(7, 9), 16);
    
    if (recordType === 0x00) { // Data record
      for (let i = 0; i < byteCount; i++) {
        flash[address + i] = parseInt(line.slice(9 + i*2, 11 + i*2), 16);
      }
    }
    // recordType 0x01 = EOF, 0x02/0x04 = extended address (jarang di AVR)
  }
  
  return flash;
}
```
