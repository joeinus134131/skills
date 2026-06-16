# AVR Instruction Set Cheatsheet — NexFluX Reference

ATmega328P punya 131 instruksi. Ini yang paling kritis untuk diimplementasi pertama.

## Prioritas Implementasi

### Tier 1 — WAJIB untuk sketch apapun bisa jalan

**Arithmetic & Logic**
| Mnemonic | Operation | Cycles | SREG |
|---|---|---|---|
| ADD Rd, Rr | Rd = Rd + Rr | 1 | Z,C,N,V,H |
| SUB Rd, Rr | Rd = Rd - Rr | 1 | Z,C,N,V,H |
| MUL Rd, Rr | R1:R0 = Rd × Rr | 2 | Z,C |
| AND Rd, Rr | Rd = Rd AND Rr | 1 | Z,N,V |
| OR Rd, Rr  | Rd = Rd OR Rr  | 1 | Z,N,V |
| EOR Rd, Rr | Rd = Rd XOR Rr | 1 | Z,N,V |
| COM Rd     | Rd = 0xFF - Rd | 1 | Z,C,N,V |
| NEG Rd     | Rd = 0x00 - Rd | 1 | Z,C,N,V,H |
| INC Rd     | Rd = Rd + 1    | 1 | Z,N,V |
| DEC Rd     | Rd = Rd - 1    | 1 | Z,N,V |

**Immediate (bekerja dengan R16–R31 saja)**
| Mnemonic | Operation | Cycles |
|---|---|---|
| LDI Rd, K  | Rd = K (0–255) | 1 |
| SUBI Rd, K | Rd = Rd - K    | 1 |
| ANDI Rd, K | Rd = Rd AND K  | 1 |
| ORI Rd, K  | Rd = Rd OR K   | 1 |
| CPI Rd, K  | Set flags for Rd - K, discard result | 1 |

**Branch & Jump**
| Mnemonic | Operation | Cycles |
|---|---|---|
| RJMP k    | PC = PC + k + 1 | 2 |
| RCALL k   | Push PC, PC = PC + k + 1 | 3 |
| RET       | PC = POP | 4 |
| RETI      | PC = POP, SREG.I = 1 | 4 |
| BREQ k    | if Z=1: PC += k | 1/2 |
| BRNE k    | if Z=0: PC += k | 1/2 |
| BRLO k    | if C=1: PC += k | 1/2 |
| BRSH k    | if C=0: PC += k | 1/2 |
| BRLT k    | if N⊕V=1: PC += k | 1/2 |
| BRGE k    | if N⊕V=0: PC += k | 1/2 |
| CP Rd, Rr | Set flags untuk Rd - Rr | 1 |
| CPC Rd,Rr | Set flags untuk Rd - Rr - C | 1 |

**Load/Store**
| Mnemonic | Operation | Cycles |
|---|---|---|
| LD Rd, X   | Rd = SRAM[X] | 2 |
| LD Rd, X+  | Rd = SRAM[X]; X++ | 2 |
| LD Rd, -X  | X--; Rd = SRAM[X] | 2 |
| ST X, Rr   | SRAM[X] = Rr | 2 |
| LDD Rd,Y+q | Rd = SRAM[Y+q] | 2 |
| STD Y+q,Rr | SRAM[Y+q] = Rr | 2 |
| LPM Rd, Z  | Rd = Flash[Z] (program memory) | 3 |
| IN Rd, A   | Rd = I/O[A] | 1 |
| OUT A, Rr  | I/O[A] = Rr | 1 |
| PUSH Rr    | SRAM[SP--] = Rr | 2 |
| POP Rd     | Rd = SRAM[++SP] | 2 |

**Bit Manipulation**
| Mnemonic | Operation | Cycles |
|---|---|---|
| SBI A, b  | I/O[A] bit b = 1 | 2 |
| CBI A, b  | I/O[A] bit b = 0 | 2 |
| SBIS A, b | Skip next if I/O[A] bit b = 1 | 1/2/3 |
| SBIC A, b | Skip next if I/O[A] bit b = 0 | 1/2/3 |
| LSR Rd    | Rd >>= 1 (logical) | 1 |
| ASR Rd    | Rd >>= 1 (arithmetic) | 1 |
| ROL Rd    | Rotate left through carry | 1 |
| ROR Rd    | Rotate right through carry | 1 |
| SWAP Rd   | Swap nibbles Rd | 1 |
| SEI       | SREG.I = 1 (enable interrupts) | 1 |
| CLI       | SREG.I = 0 (disable interrupts) | 1 |
| NOP       | No operation | 1 |
| SLEEP     | Enter sleep mode | 1 |
| WDR       | Watchdog reset | 1 |

### Tier 2 — Untuk 16-bit pointer ops (penting untuk array/pointer C++)
- MOVW Rd+1:Rd, Rr+1:Rr (copy register pair)
- ADIW Rd+1:Rd, K (add immediate to word)
- SBIW Rd+1:Rd, K (subtract immediate from word)
- LDS Rd, k (load direct from SRAM dengan 16-bit address)
- STS k, Rr (store direct to SRAM)
- IJMP (indirect jump via Z register)
- ICALL (indirect call via Z register)
- ELPM (extended load program memory, untuk flash > 64KB — bisa skip untuk ATmega328P)

### Tier 3 — Untuk multiply heavy code & edge cases
- MULS, MULSU (signed multiply)
- FMUL, FMULS, FMULSU (fractional multiply)
- DES (AES round key — bisa skip untuk MVP)

## SREG (Status Register) Bit Layout

```
Bit 7: I — Global Interrupt Enable
Bit 6: T — Bit Copy Storage
Bit 5: H — Half Carry Flag
Bit 4: S — Sign Bit (N ⊕ V)
Bit 3: V — Two's Complement Overflow
Bit 2: N — Negative Flag
Bit 1: Z — Zero Flag
Bit 0: C — Carry Flag
```

## I/O Register Map (yang perlu diemulasi)

```
Addr  Name    Fungsi
0x03  PINB    Port B Input Pins
0x04  DDRB    Port B Data Direction Register
0x05  PORTB   Port B Data Register
0x06  PINC    Port C Input Pins
0x07  DDRC    Port C Data Direction Register
0x08  PORTC   Port C Data Register
0x09  PIND    Port D Input Pins
0x0A  DDRD    Port D Data Direction Register
0x0B  PORTD   Port D Data Register
0x1E  EECR    EEPROM Control Register
0x24  ADCL    ADC Data Register Low
0x25  ADCH    ADC Data Register High
0x26  ADCSRA  ADC Control and Status Register A
0x27  ADCSRB  ADC Control and Status Register B
0x28  ADMUX   ADC Multiplexer Selection Register
0x2C  TIFR0   Timer/Counter 0 Interrupt Flag Register
0x35  TIFR1   Timer/Counter 1 Interrupt Flag Register
0x36  TIFR2   Timer/Counter 2 Interrupt Flag Register
0x3D  SPL     Stack Pointer Low
0x3E  SPH     Stack Pointer High
0x3F  SREG    Status Register
```

Extended I/O (0x60+, akses via STS/LDS):
```
0x6E  TIMSK0  Timer0 Interrupt Mask
0x6F  TIMSK1  Timer1 Interrupt Mask
0x70  TIMSK2  Timer2 Interrupt Mask
0x78  EICRA   External Interrupt Control Register A
0x79  EICRB   (tidak ada di 328P)
0x7A  EIMSK   External Interrupt Mask Register
0xB0  TCCR1A  Timer1 Control A
0xB1  TCCR1B  Timer1 Control B
0xB2  TCCR1C  Timer1 Control C
0xB4  TCNT1L  Timer1 Counter Low
0xB5  TCNT1H  Timer1 Counter High
0xC0  UCSR0A  USART Control/Status A
0xC1  UCSR0B  USART Control/Status B
0xC2  UCSR0C  USART Control/Status C
0xC4  UBRR0L  USART Baud Rate Low
0xC5  UBRR0H  USART Baud Rate High
0xC6  UDR0    USART Data Register
```
