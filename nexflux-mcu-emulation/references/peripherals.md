# Peripheral Implementations — NexFluX Reference

## UART (Serial)

Sudah ada di SKILL.md main. Tambahan:

- Baud rate default Arduino: 9600, 115200
- Emulator harus tracking UBRR register untuk compute baud rate yang aktual
- Setiap byte = 1 start bit + 8 data bits + 1 stop bit = 10 bit times
- Pada 9600 baud: 1 byte = ~1.04ms = ~16,666 cycles @ 16MHz

```typescript
class UARTBaudCalculator {
  static getBaudRate(ubrr: number, u2x: boolean = false): number {
    const divisor = u2x ? 8 : 16;
    return Math.round(16_000_000 / (divisor * (ubrr + 1)));
  }
  
  static getCyclesPerByte(baudRate: number): number {
    return Math.round((16_000_000 / baudRate) * 10); // 10 bits per byte
  }
}
```

## SPI

SPI memiliki 4 mode (CPOL × CPHA). Arduino default: Mode 0 (CPOL=0, CPHA=0).

```
MOSI: Master Out Slave In
MISO: Master In Slave Out  
SCK:  Serial Clock
SS:   Slave Select (active LOW)
```

Emulasi SPI: ketika emulator write ke SPDR register, trigger `onSPITransfer` callback.
Komponen SPI (misalnya SD card, TFT display) implement callback ini dan return byte response.

## I2C (TWI)

I2C lebih kompleks karena multi-master dan open-drain.

```typescript
interface I2CDevice {
  address: number;           // 7-bit address (0x00–0x7F)
  onWrite(data: Uint8Array): void;
  onRead(length: number): Uint8Array;
}

class I2CBus {
  private devices: Map<number, I2CDevice> = new Map();
  
  registerDevice(device: I2CDevice) {
    this.devices.set(device.address, device);
  }
  
  // Dipanggil emulator saat TWI transfer complete
  handleTransfer(address: number, isRead: boolean, data: Uint8Array): Uint8Array | null {
    const device = this.devices.get(address);
    if (!device) return null; // NACK — device tidak ada
    
    if (isRead) return device.onRead(data.length);
    device.onWrite(data);
    return new Uint8Array([0x00]); // ACK
  }
}
```

## Timer / PWM

ATmega328P punya 3 timer:
- Timer0: 8-bit, digunakan `millis()`, `delay()`, PWM pin 5 & 6
- Timer1: 16-bit, PWM pin 9 & 10, Servo library
- Timer2: 8-bit, PWM pin 3 & 11, `tone()`

Emulasi PWM: hitung duty cycle dari OCRnA/OCRnB register vs TOP value.

```typescript
function getPWMDutyCycle(ocrValue: number, topValue: number): number {
  return ocrValue / topValue; // 0.0 – 1.0
}

// Mapping ke visual brightness di PixiJS (untuk LED dengan PWM)
function dutyToAlpha(duty: number): number {
  return Math.max(0.05, duty); // minimal 5% visible saat ada PWM
}
```

## ADC (Analog-to-Digital Converter)

Arduino Uno: 10-bit ADC, 6 channel (A0–A5), referensi default 5V.

```typescript
interface ADCProvider {
  // Komponen analog (potentiometer, sensor) implement ini
  getVoltage(pin: string): number; // return 0.0–5.0V
}

class ADCEmulator {
  readChannel(analogPin: number, provider: ADCProvider): number {
    const voltage = provider.getVoltage(`A${analogPin}`);
    // 10-bit: 0–1023 untuk 0–5V
    return Math.round((voltage / 5.0) * 1023);
  }
}
```

## Interrupt Controller

ATmega328P interrupt vectors (yang paling sering dipakai):

```
0x0002  INT0        External Interrupt 0 (pin D2)
0x0004  INT1        External Interrupt 1 (pin D3)  
0x0006  PCINT0      Pin Change Interrupt Port B
0x000A  TIMER2_COMPA Timer2 Compare Match A
0x000E  TIMER1_COMPA Timer1 Compare Match A
0x0018  TIMER0_OVF  Timer0 Overflow (millis!)
0x0024  USART_RX    UART Receive Complete
0x002A  ADC         ADC Conversion Complete
```

Emulator harus:
1. Track SREG.I bit (global interrupt enable)
2. Track tiap interrupt mask bit (TIMSK, EIMSK, etc.)
3. Ketika interrupt condition terpenuhi + I=1 + mask enabled → push PC ke stack, jump ke vector
