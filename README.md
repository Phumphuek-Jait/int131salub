# 📚 INT131 Computing Platform Principles — สรุปเตรียมสอบ ครบทุกบท
### ครอบคลุม PDF 01–10 | เป้าหมาย: ทำข้อสอบได้ 80%+

---

## 📌 สารบัญ
1. [บทที่ 1: ระบบตัวเลขและการแทนข้อมูล](#บทที่-1)
2. [บทที่ 2: สถาปัตยกรรมคอมพิวเตอร์และ Pep/9](#บทที่-2)
3. [บทที่ 3: ภาษา Assembly และความเร็วการประมวลผล](#บทที่-3)
4. [บทที่ 4: ระบบปฏิบัติการ (OS)](#บทที่-4)
5. [บทที่ 5: Multitasking และ CPU Scheduling](#บทที่-5)
6. [บทที่ 6: Multi-threading และ Parallel Processing](#บทที่-6)
7. [บทที่ 7: Concurrency และ Race Conditions](#บทที่-7)
8. [บทที่ 8: System Calls และ Memory Hierarchy](#บทที่-8)
9. [บทที่ 9: Virtual Memory](#บทที่-9)
10. [บทที่ 10: อุปกรณ์ I/O](#บทที่-10)
11. [บทที่ 11: File Systems](#บทที่-11)
12. [สรุปสูตรและจุดสำคัญ (Quick Reference)](#quick-reference)

---

## บทที่ 1
# 🔢 ระบบตัวเลขและการแทนข้อมูล

## 1.1 ระบบตัวเลข

| ระบบ | ฐาน | ตัวเลขที่ใช้ | ตัวอย่าง |
|------|-----|-------------|----------|
| Binary | 2 | 0, 1 | 1010₂ = 10₁₀ |
| Octal | 8 | 0–7 | 12₈ = 10₁₀ |
| Decimal | 10 | 0–9 | 10₁₀ |
| Hexadecimal | 16 | 0–9, A–F | 0xA = 10₁₀ |

### การแปลงเลข
- **Decimal → Binary**: หารด้วย 2 ไปเรื่อยๆ เก็บเศษ อ่านจากล่างขึ้นบน
- **Binary → Hex**: จับกลุ่ม 4 บิต แล้วแปลงแต่ละกลุ่ม
  - ตัวอย่าง: `1010 1111` = `AF` (hex)
- **Hex → Binary**: แปลงแต่ละตัวอักษร hex เป็น 4 บิต

### หน่วยข้อมูล
| หน่วย | ขนาด |
|-------|------|
| Bit | 0 หรือ 1 |
| Nibble | 4 bits |
| Byte | 8 bits |
| Word | ขึ้นอยู่กับ CPU (Pep/9 = 2 bytes) |
| Kilobyte (KB) | 1,024 bytes (2¹⁰) |
| Megabyte (MB) | 1,024 KB |
| Gigabyte (GB) | 1,024 MB |
| Terabyte (TB) | 1,024 GB |

## 1.2 การแทนอักขระ (Character Encoding)

### ASCII
- **Standard ASCII**: 7 bits → แทนได้ 128 ตัวอักษร (0–127)
- **Extended ASCII**: 8 bits → แทนได้ 256 ตัวอักษร (0–255)
- ตัวอย่าง: 'A' = 65₁₀ = 0x41, 'a' = 97₁₀ = 0x61, '0' = 48₁₀ = 0x30

### Unicode / UTF-8
- **Unicode**: มาตรฐานสากลรองรับตัวอักษรทุกภาษาในโลก
- **UTF-8**: การเข้ารหัสแบบ variable-length 1–4 bytes
  - ตัวอักษร ASCII → 1 byte (เข้ากันได้กับ ASCII เดิม)
  - ตัวอักษรยุโรป → 2 bytes
  - อักษรเอเชีย (รวมภาษาไทย) → 3 bytes
  - อักขระพิเศษอื่นๆ → 4 bytes
- **UTF-16**: ใช้ 2 หรือ 4 bytes
- **UTF-32**: ใช้ 4 bytes ตายตัว

---

## บทที่ 2
# 🖥️ สถาปัตยกรรมคอมพิวเตอร์และ Pep/9

## 2.1 Von Neumann Architecture

**หลักการสำคัญ (Stored Program Concept)**:
- โปรแกรมและข้อมูลเก็บอยู่ใน **memory เดียวกัน**
- CPU อ่านคำสั่งจาก memory มาประมวลผล
- คำสั่งและข้อมูลเป็น binary เหมือนกัน

**องค์ประกอบหลัก**:
```
┌─────────────────────────────────────┐
│              CPU                    │
│  ┌──────────┐  ┌──────────────────┐ │
│  │   ALU    │  │  Control Unit    │ │
│  └──────────┘  └──────────────────┘ │
│  ┌──────────────────────────────┐   │
│  │        Registers             │   │
│  └──────────────────────────────┘   │
└───────────────┬─────────────────────┘
                │ System Bus
    ┌───────────┼───────────┐
    ▼           ▼           ▼
  Memory      Input      Output
```

## 2.2 Harvard Architecture
- **แยก** memory สำหรับโปรแกรม (Instructions) และข้อมูล (Data)
- เร็วกว่า Von Neumann เพราะสามารถ Fetch instruction และ Read/Write data พร้อมกัน
- ใช้ใน microcontroller, DSP, และ CPU cache สมัยใหม่

| | Von Neumann | Harvard |
|--|-------------|---------|
| Memory | รวม (shared) | แยก (separate) |
| ความเร็ว | ช้ากว่า | เร็วกว่า |
| ตัวอย่าง | PC ทั่วไป | Arduino, DSP |

## 2.3 ส่วนประกอบของ CPU

| ส่วนประกอบ | หน้าที่ |
|-----------|---------|
| **ALU** (Arithmetic Logic Unit) | คำนวณเลขและ logical operations (+, -, AND, OR, NOT) |
| **FPU** (Floating Point Unit) | คำนวณทศนิยม (float, double) |
| **Control Unit** | ควบคุมการทำงานของ CPU ทั้งหมด |
| **Decode Unit** | ถอดรหัสคำสั่ง (instruction) |
| **Prefetch Unit** | โหลดคำสั่งล่วงหน้า (pipelining) |
| **Bus Interface Unit** | จัดการการสื่อสารกับ memory และอุปกรณ์ภายนอก |
| **Internal Cache** | L1/L2 cache ภายใน CPU |

### Registers ของ CPU
| Register | ชื่อเต็ม | หน้าที่ |
|----------|---------|---------|
| **PC** | Program Counter | เก็บ address คำสั่งถัดไปที่จะ fetch |
| **IR** | Instruction Register | เก็บคำสั่งที่กำลัง execute อยู่ |
| **MAR** | Memory Address Register | เก็บ address ที่จะอ่าน/เขียน memory |
| **MDR** | Memory Data Register | เก็บข้อมูลที่รับ/ส่งจาก memory |
| **SP** | Stack Pointer | ชี้ไปยัง top of stack |

## 2.4 Fetch-Decode-Execute Cycle (FDE Cycle)

```
┌─────────────────────────────────────────────────────┐
│                   FDE Cycle                          │
│                                                      │
│  1. FETCH    → PC → MAR → Memory → MDR → IR          │
│               PC ← PC + ขนาดคำสั่ง                   │
│                                                      │
│  2. DECODE   → Control Unit วิเคราะห์คำสั่งใน IR    │
│                                                      │
│  3. GET DATA → ดึงข้อมูลที่ต้องการ (ถ้ามี operand)   │
│                                                      │
│  4. EXECUTE  → ALU ประมวลผล                          │
│               เก็บผลลัพธ์กลับ register/memory       │
└─────────────────────────────────────────────────────┘
```

**ขั้นตอนละเอียด**:
1. **Fetch**: คัดลอกคำสั่งจาก memory address ที่ PC ชี้อยู่ → ใส่ใน IR, PC เพิ่มขึ้น
2. **Decode**: Control Unit วิเคราะห์ opcode ใน IR ว่าเป็นคำสั่งอะไร
3. **Get Data**: ถ้าคำสั่งต้องการข้อมูลจาก memory ก็ดึงมา
4. **Execute**: ALU ทำการคำนวณ/ประมวลผล เก็บผลลัพธ์

## 2.5 Pep/9 Virtual Machine

**ข้อมูลพื้นฐาน**:
- เป็น **virtual computer** จำลองสำหรับการเรียนรู้ (ไม่ใช่ CPU จริง)
- มี **40 คำสั่ง** (machine language instructions)
- **8 addressing modes**
- **RAM**: 65,536 bytes (64 KB) = addresses 0x0000 – 0xFFFF
- **Word size**: 2 bytes (16 bits)
- **Byte order**: **Big Endian** (byte สำคัญอยู่ address ต่ำ)

### Registers ของ Pep/9
| Register | ขนาด | หน้าที่ |
|----------|------|---------|
| **A** (Accumulator) | 16 bits | register หลักสำหรับคำนวณ |
| **X** (Index register) | 16 bits | ใช้สำหรับ indexed addressing |
| **PC** | 16 bits | Program Counter |
| **SP** | 16 bits | Stack Pointer |
| **IR** | 24 bits | Instruction Register |
| **N** | 1 bit | Negative flag (ผลลัพธ์ติดลบ) |
| **Z** | 1 bit | Zero flag (ผลลัพธ์เป็น 0) |
| **V** | 1 bit | oVerflow flag (ล้น signed) |
| **C** | 1 bit | Carry flag (ล้น unsigned) |

### Memory-Mapped I/O
- **Input** (stdin): address `0xFC15`
- **Output** (stdout): address `0xFC16`

### รูปแบบคำสั่ง (Instruction Format)
```
Nonunary (3 bytes):
┌──────────────────┬──────────────────────────────────────┐
│  Byte 0 (opcode) │  Bytes 1–2 (operand specifier)       │
│  8 bits          │  16 bits                             │
└──────────────────┴──────────────────────────────────────┘

Unary (1 byte):
┌──────────────────┐
│  Byte 0 (opcode) │
│  8 bits          │
└──────────────────┘
```

### Addressing Modes (8 modes)
| Mode | ตัวย่อ | ความหมาย |
|------|--------|----------|
| **Immediate** | i | operand คือค่าตัวเลขโดยตรง |
| **Direct** | d | operand คือ address ของข้อมูล |
| **Indirect** | n | operand คือ address ของ address ของข้อมูล |
| **Stack-relative** | s | offset จาก Stack Pointer |
| **Stack-relative deferred** | sf | เหมือน s แต่ indirect อีกชั้น |
| **Indexed** | x | address = operand + X register |
| **Stack-indexed** | sx | address = SP + X + operand |
| **Stack-deferred indexed** | sfx | รวม stack-deferred + indexed |

**ตัวอย่างความแตกต่าง**:
- `LDWA 5,i` → A ← 5 (ค่า 5 โดยตรง)
- `LDWA 5,d` → A ← Mem[5] (ค่าที่ address 5)
- `LDWA 5,n` → A ← Mem[Mem[5]] (ค่าที่ address ที่เก็บอยู่ใน address 5)

### คำสั่งสำคัญ Pep/9
```
; Load/Store
LDWA  operand,mode    ; Load Word to A
LDBA  operand,mode    ; Load Byte to A
STWA  operand,mode    ; Store Word from A
STBA  operand,mode    ; Store Byte from A
LDWX  operand,mode    ; Load Word to X
STWX  operand,mode    ; Store Word from X

; Arithmetic
ADDA  operand,mode    ; A ← A + operand
SUBA  operand,mode    ; A ← A - operand
ANDA  operand,mode    ; A ← A AND operand
ORA   operand,mode    ; A ← A OR operand

; Compare
CPWA  operand,mode    ; Compare Word with A (set NZVC)
CPBA  operand,mode    ; Compare Byte with A

; Branch
BR    operand,mode    ; Branch unconditional
BRLE  operand,mode    ; Branch if Less or Equal (N or Z)
BRLT  operand,mode    ; Branch if Less Than (N)
BREQ  operand,mode    ; Branch if Equal (Z)
BRNE  operand,mode    ; Branch if Not Equal (!Z)
BRGE  operand,mode    ; Branch if Greater or Equal (!N)
BRGT  operand,mode    ; Branch if Greater Than (!N and !Z)
BROV  operand,mode    ; Branch if Overflow (V)

; I/O
DECI  operand,mode    ; Read decimal integer
DECO  operand,mode    ; Write decimal integer
STRO  operand,mode    ; Write string
CHARI operand,mode    ; Read character
CHARO operand,mode    ; Write character

; Other
STOP                  ; Halt program (unary)
NOP                   ; No operation (unary)
```

### Pseudo-ops (Assembler Directives)
| Pseudo-op | ความหมาย |
|-----------|----------|
| `.ADDRSS sym` | ใส่ address ของ symbol |
| `.ASCII "str"` | จอง memory สำหรับ string |
| `.BLOCK n` | จอง n bytes (ไม่กำหนดค่า) |
| `.BYTE n` | จอง 1 byte กำหนดค่าเป็น n |
| `.WORD n` | จอง 2 bytes กำหนดค่าเป็น n |
| `.EQUATE n` | กำหนดชื่อสัญลักษณ์ให้มีค่า n |
| `.END` | สิ้นสุดโปรแกรม assembly |

### ตัวอย่างโปรแกรม Assembly (แสดงผล "Hi")
```asm
        LDBA    0x000D,d    ; โหลดตัวอักษร 'H' (address 0x000D)
        STBA    0xFC16,d    ; แสดงผลออก output
        LDBA    0x000E,d    ; โหลดตัวอักษร 'i' (address 0x000E)
        STBA    0xFC16,d    ; แสดงผลออก output
        STOP                ; หยุดโปรแกรม
        .ASCII  "Hi"        ; ข้อมูล: ตัวอักษร H, i
        .END
```

---

## บทที่ 3
# ⚡ ภาษา Assembly และความเร็วการประมวลผล

## 3.1 Machine Language vs Assembly Language

| | Machine Language | Assembly Language |
|--|-----------------|------------------|
| รูปแบบ | Binary (0 และ 1) | Mnemonics (LDWA, ADDA ฯลฯ) |
| อ่านได้ | ยากมาก | พอเข้าใจได้ |
| แปลโดย | — | **Assembler** |
| ระดับ | ต่ำสุด | ต่ำ (Low-level) |

**Assembler** = โปรแกรมแปล Assembly → Machine Language (binary)

**High-Level Language** (C, Python, Java) → **Compiler/Interpreter** → Machine Language

## 3.2 ความเร็วในการประมวลผล

### หน่วยความเร็ว Clock
| หน่วย | ค่า |
|-------|-----|
| **Hz** (Hertz) | 1 รอบ/วินาที |
| **MHz** | 10⁶ รอบ/วินาที |
| **GHz** | 10⁹ รอบ/วินาที |

**Clock Period** = 1 / Clock Frequency
- ตัวอย่าง: CPU 2 GHz → Period = 1/(2×10⁹) = 0.5 ns

### หน่วยความเร็วการประมวลผล
| หน่วย | ความหมาย |
|-------|----------|
| **MIPS** | Million Instructions Per Second |
| **MFLOPS** | Million Floating-point Operations Per Second |
| **GFLOPS** | Giga FLOPS (10⁹) |
| **TFLOPS** | Tera FLOPS (10¹²) |
| **PFLOPS** | Peta FLOPS (10¹⁵) |

### สมการประสิทธิภาพ (General Performance Equation)

```
เวลา/โปรแกรม = (จำนวนคำสั่ง/โปรแกรม) × (cycles/คำสั่ง) × (เวลา/cycle)
```

- **CPI** = Cycles Per Instruction (เฉลี่ย)
- **Clock Period** = 1/f
- ลดเวลาได้โดย: ลดจำนวนคำสั่ง, ลด CPI, เพิ่มความเร็ว clock

## 3.3 CISC vs RISC

| | CISC | RISC |
|--|------|------|
| ย่อมาจาก | Complex Instruction Set Computer | Reduced Instruction Set Computer |
| จำนวนคำสั่ง | มาก (หลายร้อย) | น้อย (หลักสิบ) |
| ขนาดคำสั่ง | ต่างกัน (variable) | เท่ากัน (fixed) |
| CPI | สูง | ต่ำ (เกือบ 1) |
| ตัวอย่าง | x86 (Intel, AMD) | ARM, MIPS, RISC-V |
| ใช้ใน | Desktop, Server | Mobile, Embedded |
| Pipelining | ยากกว่า | ง่ายกว่า |

---

## บทที่ 4
# 🖥️ ระบบปฏิบัติการ (OS)

## 4.1 OS คืออะไร?

**Operating System** = โปรแกรมที่เป็นตัวกลางระหว่างผู้ใช้/โปรแกรม กับ Hardware

**หน้าที่หลักของ OS**:
1. จัดการ CPU (Process/Thread Scheduling)
2. จัดการ Memory
3. จัดการ I/O devices
4. จัดการ File System
5. ให้ security และ protection
6. ให้ user interface

## 4.2 Kernel และ User Space

```
┌────────────────────────────────────────┐
│           User Space                   │
│  ┌──────────┐  ┌──────────┐           │
│  │  App 1   │  │  App 2   │ ...       │
│  └──────────┘  └──────────┘           │
├────────────────────────────────────────┤
│  System Call Interface                 │
├────────────────────────────────────────┤
│           Kernel Space                 │
│  ┌─────────────────────────────────┐   │
│  │           Kernel                │   │
│  │  (Process Mgmt, Memory Mgmt,    │   │
│  │   File System, Device Drivers)  │   │
│  └─────────────────────────────────┘   │
├────────────────────────────────────────┤
│              Hardware                  │
└────────────────────────────────────────┘
```

- **Kernel Space**: รหัสที่รันใน privileged mode เต็มสิทธิ์เข้าถึง hardware
- **User Space**: โปรแกรมทั่วไปรันที่นี่ ไม่มีสิทธิ์เข้าถึง hardware โดยตรง
- **System Call**: ทางผ่านที่ User Space ขอบริการจาก Kernel

## 4.3 Process

**Process** = โปรแกรมที่กำลังทำงาน (Program in Execution)

**องค์ประกอบของ Process**:
- **Code** (Text Section): คำสั่งโปรแกรม
- **Stack**: local variables, function calls
- **Heap**: dynamic memory (malloc/new)
- **Data**: global/static variables
- **PCB**: ข้อมูล meta ของ process

### Process Control Block (PCB)
เก็บข้อมูลทั้งหมดของ process:
- Process ID (PID)
- สถานะ (State)
- Program Counter
- Register values
- Memory limits
- Open files
- Scheduling info
- I/O status

### Process States (5 สถานะ)
```
         admit
new ──────────────► ready ◄──────────────────┐
                      │                       │
              dispatch│                       │ I/O complete /
                      ▼                       │ interrupt
                   running ──────────────► waiting
                      │
              exit    │
                      ▼
                 terminated
```

| สถานะ | ความหมาย |
|-------|----------|
| **New** | สร้าง process ขึ้นมาใหม่ |
| **Ready** | รอ CPU |
| **Running** | กำลังใช้ CPU อยู่ |
| **Waiting** | รอ I/O หรือ event |
| **Terminated** | ทำงานเสร็จ/ถูกยกเลิก |

## 4.4 Context Switching

เมื่อ OS ต้องสลับ CPU จาก Process A ไป Process B:
1. บันทึกสถานะ Process A → PCB ของ A
2. โหลดสถานะ Process B จาก PCB ของ B → CPU
3. เริ่มรัน Process B

**ต้นทุน**: Context switch มี overhead (ใช้เวลา CPU แต่ไม่ทำงานจริง)

---

## บทที่ 5
# ⏱️ Multitasking และ CPU Scheduling

## 5.1 Multitasking

**Multitasking** = การทำงานหลาย process พร้อมกัน (บน CPU เดียว ทำสลับกันเร็วมาก)

### 2 ประเภท
| | Cooperative Multitasking | Preemptive Multitasking |
|--|--------------------------|------------------------|
| ควบคุมโดย | Process เอง (สละ CPU เอง) | OS บังคับสลับ |
| ความน่าเชื่อถือ | ต่ำ (process เดียวล็อกระบบได้) | สูง |
| ตัวอย่าง | Windows 3.x, Mac OS 9 | Windows NT+, Linux, macOS |

## 5.2 CPU Scheduling Algorithms

### 1. FCFS (First Come First Served)
- **ไม่มี preemption**
- process ที่มาก่อนได้ CPU ก่อน
- ง่าย แต่อาจเกิด **Convoy Effect** (process ใหญ่ block process เล็ก)

**ตัวอย่าง**:
| Process | Burst Time | Arrival |
|---------|-----------|---------|
| P1 | 24 ms | 0 |
| P2 | 3 ms | 0 |
| P3 | 3 ms | 0 |
- ลำดับ: P1 → P2 → P3
- Average Waiting Time = (0 + 24 + 27) / 3 = 17 ms

### 2. SJF (Shortest Job First)
- เลือก process ที่ใช้ CPU เวลาน้อยที่สุดก่อน
- **ให้ Average Waiting Time ต่ำที่สุด** (optimal)
- ปัญหา: ต้องรู้ burst time ล่วงหน้า (ทำได้ยากในทางปฏิบัติ)
- มีทั้ง **non-preemptive** และ **preemptive** (SRTF = Shortest Remaining Time First)

### 3. Round Robin (RR)
- แต่ละ process ได้ CPU ตาม **time quantum** ที่กำหนด (เช่น 10 ms)
- ถ้าไม่เสร็จใน quantum → ถูก preempt ไปต่อแถว
- เหมาะกับ **time-sharing systems**
- ประสิทธิภาพขึ้นอยู่กับ quantum:
  - Quantum ใหญ่ → เหมือน FCFS
  - Quantum เล็ก → context switch overhead สูง

### 4. Priority Scheduling
- แต่ละ process มี priority number
- CPU ไปที่ process ที่มี priority สูงสุด
- ปัญหา: **Starvation** (process priority ต่ำรอนานมาก)
- แก้ด้วย **Aging** (เพิ่ม priority ตามเวลาที่รอ)

### สรุปเปรียบเทียบ
| Algorithm | Preemptive | เหมาะกับ | ข้อเสีย |
|-----------|-----------|---------|---------|
| FCFS | ไม่ | batch systems | Convoy Effect |
| SJF | ทั้งสองแบบ | batch | ต้องรู้ burst time |
| RR | ใช่ | interactive | ต้องเลือก quantum ดีๆ |
| Priority | ทั้งสองแบบ | real-time | Starvation |

---

## บทที่ 6
# 🔀 Multi-threading และ Parallel Processing

## 6.1 Thread คืออะไร?

**Thread** = หน่วยการทำงานเล็กๆ ภายใน Process

- Process หนึ่งมีได้หลาย Thread
- Threads ภายใน Process เดียวกัน **ใช้ memory ร่วมกัน** (Heap, Code, Data)
- แต่แต่ละ Thread มี **Stack** และ **Register** ของตัวเอง

```
Process
├── Code  ─────────────── (ร่วมกัน)
├── Data  ─────────────── (ร่วมกัน)
├── Heap  ─────────────── (ร่วมกัน)
├── Thread 1: Stack + Registers
├── Thread 2: Stack + Registers
└── Thread 3: Stack + Registers
```

### Process vs Thread
| | Process | Thread |
|--|---------|--------|
| Memory | แยกกัน | ร่วมกัน |
| สร้าง | ช้า (overhead สูง) | เร็ว |
| สื่อสาร | ยาก (IPC ต้องใช้ OS) | ง่าย (shared memory) |
| Crash | ไม่กระทบ process อื่น | อาจกระทบ thread อื่น |

## 6.2 Thread Models

### Many-to-One
```
User Threads (หลาย) → Kernel Thread (1)
```
- ง่าย แต่ถ้า thread หนึ่ง block ทั้งหมด block
- ไม่ใช้ประโยชน์จาก multi-core

### One-to-One
```
User Thread (1) → Kernel Thread (1)
```
- ทุก user thread มี kernel thread คู่
- ใช้ multi-core ได้ดี
- ตัวอย่าง: Windows, Linux (pthreads)

### Many-to-Many
```
User Threads (หลาย) → Kernel Threads (หลาย แต่น้อยกว่า)
```
- ยืดหยุ่นที่สุด
- OS จัดการ mapping

## 6.3 Parallelism vs Concurrency

| | Parallelism | Concurrency |
|--|-------------|-------------|
| ความหมาย | ทำงาน**พร้อมกันจริงๆ** | จัดการหลายงาน**ในเวลาเดียวกัน** (อาจสลับกัน) |
| ต้องการ | Multi-core CPU | ไม่จำเป็น |
| ตัวอย่าง | 4 threads บน 4 core | Web server จัดการ 1000 requests บน 1 core |

**Types of Parallelism**:
- **Data Parallelism**: แบ่งข้อมูลให้แต่ละ core ทำ operation เดียวกัน
- **Task Parallelism**: แบ่งงาน (tasks) ต่างกันให้แต่ละ core

## 6.4 Hyper-Threading (Intel)

- 1 Physical Core แสดงตัวเป็น **2 Logical Cores**
- ใช้ส่วนประกอบ CPU ที่ idle ในช่วง pipeline stall
- เพิ่มประสิทธิภาพ ~20–30% ไม่ใช่ 2x

## 6.5 Amdahl's Law ⭐

**สูตร**: 
```
Speedup = 1 / (S + (1-S)/N)
```

- **S** = สัดส่วนของโปรแกรมที่ทำงานแบบ serial (ขนาน**ไม่ได้**)
- **N** = จำนวน core/processors
- **1-S** = สัดส่วนที่ทำงานแบบขนานได้

**ตัวอย่าง**:
- โปรแกรมมีส่วน serial 20% (S = 0.20) ใช้ 4 cores (N=4)
- Speedup = 1 / (0.20 + 0.80/4) = 1 / (0.20 + 0.20) = 1/0.40 = **2.5x**

**ข้อสรุปสำคัญ**: 
- ถ้า S = 0% (parallel ได้ทั้งหมด) → Speedup = N (linear)
- ถ้า S = 20% → maximum speedup ไม่เกิน **5x** แม้จะมี core ∞

---

## บทที่ 7
# 🔒 Concurrency และ Race Conditions

## 7.1 Race Condition

**Race Condition** = เกิดเมื่อ thread/process 2 ตัวขึ้นไป access ข้อมูลร่วมกัน และผลลัพธ์ขึ้นอยู่กับลำดับการทำงาน (timing)

**ตัวอย่างคลาสสิก**:
```
ตัวแปร counter = 0

Thread A              Thread B
read counter (0)      read counter (0)
counter + 1 → 1       counter + 1 → 1
write counter = 1     write counter = 1

ผลลัพธ์ที่ถูก: 2
ผลลัพธ์จริง: 1  ← RACE CONDITION!
```

## 7.2 Critical Section

**Critical Section** = ส่วนของโค้ดที่เข้าถึง shared resource (ต้องมีแค่ process เดียวเข้าได้ในแต่ละครั้ง)

### เงื่อนไข 3 ข้อของ Critical Section Solution
1. **Mutual Exclusion**: มีแค่ process เดียวใน critical section
2. **Progress**: ถ้าไม่มีใครอยู่ใน critical section process ที่รออยู่ต้องได้เข้า
3. **Bounded Waiting**: process ต้องรอจำกัด (ไม่รอตลอดไป)

## 7.3 Mutex Lock (Mutual Exclusion Lock)

```
acquire(lock)    ← ถ้าล็อคว่าง → lock; ถ้าล็อคไม่ว่าง → รอ (busy wait)
  ... critical section ...
release(lock)    ← ปล่อยล็อค
```

- **Spinlock**: รอแบบ busy-wait (loop ตรวจสอบ) ใช้ CPU สูงแต่ delay ต่ำ
- **Blocking lock**: suspend thread แล้วรอ signal

## 7.4 Semaphore

**Semaphore** = ตัวแปรจำนวนเต็ม ควบคุมการ access resource

### Binary Semaphore (= Mutex)
- ค่า: 0 หรือ 1 เท่านั้น
- `wait(S)`: S-- ; ถ้า S < 0 → block
- `signal(S)`: S++ ; ถ้ามี process รออยู่ → wake up

### Counting Semaphore
- ค่า: 0 ถึง N (จำนวน resource ที่มี)
- ใช้จัดการ resource pool (เช่น database connections 10 อัน)

**ตัวอย่าง**:
```
Semaphore mutex = 1
wait(mutex)        ← เข้า critical section
  ... use shared resource ...
signal(mutex)      ← ออก critical section
```

## 7.5 Deadlock

**Deadlock** = สถานการณ์ที่ process ต่างรอกันและกัน ไม่มีใครทำงานต่อได้

### 4 เงื่อนไขที่ทำให้เกิด Deadlock (ต้องครบทุกข้อ)
1. **Mutual Exclusion**: resource ใช้ได้ทีละ process
2. **Hold and Wait**: process ถือ resource อยู่ และรอ resource เพิ่ม
3. **No Preemption**: ไม่สามารถยึด resource คืนได้
4. **Circular Wait**: มี chain การรอเป็น cycle (A รอ B, B รอ C, C รอ A)

### วิธีจัดการ Deadlock
| วิธี | คำอธิบาย |
|------|----------|
| **Prevention** | ออกแบบระบบไม่ให้เข้าเงื่อนไขข้อใดข้อหนึ่ง |
| **Avoidance** | ตรวจสอบก่อนให้ resource (Banker's Algorithm) |
| **Detection + Recovery** | ยอมให้ deadlock เกิด แล้วค่อยแก้ |
| **Ignore** | (Ostrich Algorithm) ส่วนใหญ่ใช้วิธีนี้ในทางปฏิบัติ |

---

## บทที่ 8
# 📞 System Calls และ Memory Hierarchy

## 8.1 System Calls

**System Call** = กลไกที่ให้ User Space โปรแกรมขอบริการจาก OS Kernel

### ประเภทของ System Calls
| ประเภท | ตัวอย่าง |
|--------|---------|
| **Process Control** | fork(), exec(), exit(), wait() |
| **File Management** | open(), read(), write(), close(), delete() |
| **Device Management** | ioctl(), read(), write() |
| **Information Maintenance** | getpid(), time(), alarm() |
| **Communication** | pipe(), socket(), send(), recv() |
| **Protection** | chmod(), chown(), umask() |

### กลไกการเรียก System Call
```
User Program
    │
    │ 1. เรียก system call (เช่น read())
    ▼
System Call Interface (Trap/Interrupt)
    │
    │ 2. สลับจาก User Mode → Kernel Mode
    ▼
Kernel
    │
    │ 3. ทำงานตาม system call
    ▼
    │ 4. Return ค่ากลับ + สลับกลับ User Mode
    ▼
User Program (ต่อ)
```

- ใช้ **software interrupt** (trap) เพื่อเปลี่ยน mode
- **User Mode**: สิทธิ์จำกัด ไม่เข้า hardware โดยตรง
- **Kernel Mode**: สิทธิ์เต็ม เข้าถึงได้ทุกอย่าง

## 8.2 Memory Hierarchy

```
เร็ว/แพง/เล็ก
     ▲
     │  Registers (bytes, < 1 ns)
     │  L1 Cache (KBs, ~1 ns)
     │  L2 Cache (MBs, ~5 ns)
     │  L3 Cache (MBs–GBs, ~20 ns)
     │  Main Memory / RAM (GBs, ~100 ns)
     │  SSD (TBs, ~100 μs)
     │  HDD (TBs, ~10 ms)
     │  Network / Cloud Storage (∞, variable)
     ▼
ช้า/ถูก/ใหญ่
```

### Locality of Reference (หลักการ locality)
- **Temporal Locality**: ถ้าเพิ่งใช้ data item → น่าจะใช้อีกเร็วๆ นี้ (เก็บ cache)
- **Spatial Locality**: ถ้าใช้ address X → น่าจะใช้ X+1, X+2 ด้วย (cache line)

## 8.3 Cache Memory

**Cache** = หน่วยความจำเร็วขนาดเล็กที่เก็บ copy ของข้อมูลที่ใช้บ่อย

### Cache Terms
- **Cache Hit**: ข้อมูลอยู่ใน cache → เร็ว
- **Cache Miss**: ข้อมูลไม่อยู่ใน cache → ไปดึงจาก RAM
- **Cache Line/Block**: หน่วยการเก็บข้อมูลใน cache (เช่น 64 bytes)
- **Hit Rate** = (cache hits) / (total accesses)

### Cache Mapping Policies
| วิธี | ข้อดี | ข้อเสีย |
|------|-------|---------|
| **Direct-mapped** | ง่าย เร็ว | conflict misses สูง |
| **Set-associative** | สมดุล | ซับซ้อนกว่า |
| **Fully-associative** | ยืดหยุ่นสูงสุด | แพง ช้า |

### Cache Replacement Policies
- **LRU** (Least Recently Used): ไล่ตัวที่ไม่ได้ใช้นานที่สุดออก (นิยม)
- **FIFO**: ไล่ตัวเก่าที่สุดออก
- **Random**: สุ่มไล่

## 8.4 Memory Management

**หน้าที่ OS ในการจัดการ Memory**:
- **Allocation**: จัดสรร memory ให้ process
- **Deallocation**: คืน memory เมื่อ process สิ้นสุด
- **Protection**: ป้องกันไม่ให้ process เข้า memory ของ process อื่น

### Fragmentation
- **Internal Fragmentation**: จอง memory ให้ process มากกว่าที่ใช้จริง
- **External Fragmentation**: มี free blocks เล็กๆ กระจาย ไม่ติดกัน ใช้ประโยชน์ได้ยาก

---

## บทที่ 9
# 💾 Virtual Memory

## 9.1 Virtual Memory คืออะไร?

**Virtual Memory** = เทคนิคที่ทำให้ process "เห็น" address space ใหญ่กว่า physical RAM ที่มีจริง

**ประโยชน์**:
1. ให้ process มี address space ขนาดใหญ่ (เช่น 4 GB บน 32-bit)
2. แยก address space ของแต่ละ process ออกจากกัน (protection)
3. ใช้ RAM ร่วมกัน (shared libraries)
4. ทำงานกับโปรแกรมที่ใหญ่กว่า RAM ได้

## 9.2 Paging

**Paging** = แบ่ง virtual address space เป็น **pages** ขนาดเท่าๆ กัน และแบ่ง physical memory เป็น **frames** ขนาดเดียวกัน

```
Virtual Address Space          Physical Memory
┌────────────┐                ┌────────────┐
│  Page 0    │ ─────────────► │  Frame 2   │
├────────────┤                ├────────────┤
│  Page 1    │ ─────────────► │  Frame 5   │
├────────────┤                ├────────────┤
│  Page 2    │ ──(on disk)    │  Frame 0   │
├────────────┤                ├────────────┤
│  Page 3    │ ─────────────► │  Frame 7   │
└────────────┘                └────────────┘
```

- **Page Table**: ตารางบอกว่า virtual page → physical frame ไหน
- Page size ทั่วไป: 4 KB

### Address Translation
```
Virtual Address = [Page Number | Page Offset]
                         │
                         ▼ (Page Table lookup)
Physical Address = [Frame Number | Page Offset]
```

## 9.3 Page Fault

**Page Fault** = เกิดเมื่อ process เข้าถึง page ที่ยังไม่ได้โหลดใน RAM

**ขั้นตอน**:
1. CPU พบว่า page ไม่อยู่ใน RAM → ส่ง Page Fault exception ไป OS
2. OS ค้นหา page บน disk (swap space)
3. OS หา free frame ใน RAM (อาจต้อง evict page อื่น)
4. โหลด page จาก disk → RAM
5. อัพเดท Page Table
6. Resume การทำงานของ process

**ต้นทุน**: Page fault ช้ามาก เพราะต้องเข้าถึง disk

## 9.4 TLB (Translation Lookaside Buffer)

**TLB** = cache สำหรับ Page Table entries (hardware)

```
Virtual Address
      │
      ▼
   TLB Check
   /        \
  Hit        Miss
  │           │
  ▼           ▼
Frame #   Page Table (RAM)
              │
              ▼
           Frame #
           (+ update TLB)
```

- **TLB Hit**: แปล address เร็วมาก (1–2 clock cycles)
- **TLB Miss**: ต้องไปดู Page Table ใน RAM (ช้ากว่า)
- TLB ใช้ **fully-associative** mapping
- ทุก context switch ต้องล้าง TLB (หรือใช้ ASID tag)

## 9.5 Page Replacement Algorithms

เมื่อ RAM เต็มและต้องเอา page ออกเพื่อเอา page ใหม่เข้า:

### FIFO (First In First Out)
- ไล่ page ที่เข้ามาเก่าที่สุดออก
- ง่าย แต่ไม่เหมาะสมที่สุด
- ข้อเสีย: **Bélády's Anomaly** (เพิ่ม frames อาจทำให้ page faults มากขึ้น!)

### LRU (Least Recently Used) ⭐
- ไล่ page ที่ไม่ได้ใช้นานที่สุดออก
- ดีกว่า FIFO ใกล้เคียง Optimal
- ต้องการ hardware support หรือ approximation

### Optimal Algorithm
- ไล่ page ที่จะไม่ถูกใช้นานที่สุดในอนาคตออก
- **ดีที่สุด** แต่ทำไม่ได้จริง (ต้องรู้อนาคต)
- ใช้เป็น benchmark เปรียบเทียบ

**ตัวอย่าง**:
```
Reference string: 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7
Frames: 3

FIFO: 15 page faults
LRU:  12 page faults
Optimal: 9 page faults
```

## 9.6 Thrashing

**Thrashing** = สถานการณ์ที่ process ใช้เวลาส่วนใหญ่ไปกับการ swap pages มากกว่าทำงานจริง

**สาเหตุ**: มี process มากเกินไป แต่ RAM น้อย → page fault สูงมาก

```
CPU Utilization
     ▲
     │         ●
     │       ●   
     │     ●    ← จุดสูงสุด (Optimal)
     │   ●      
     │  ●       
     │ ●         ← Thrashing zone ▼
     └──────────────────────────────►
           Degree of Multiprogramming
```

**วิธีแก้**: ลด degree of multiprogramming (ลด process ที่รัน)

## 9.7 Segmentation

**Segmentation** = แบ่ง address space เป็น **segments** ขนาดต่างกันตามความหมาย (code, data, stack, heap)

- ต่างจาก Paging ที่ page ขนาดเท่ากันและไม่มีความหมาย
- ผู้ใช้มองเห็น segments
- อาจเกิด external fragmentation

**ระบบสมัยใหม่**: ใช้ Paging + Segmentation รวมกัน

---

## บทที่ 10
# 🖱️ อุปกรณ์ I/O

## 10.1 ประเภทอุปกรณ์ I/O

### Block Devices
- ข้อมูลเป็น **blocks** ขนาดคงที่ (เช่น 512 bytes, 4 KB)
- สามารถ random access ได้
- ตัวอย่าง: HDD, SSD, USB drive, optical disc

### Character Devices
- ข้อมูลเป็น **stream of bytes** (ทีละตัวอักษร)
- ต้องอ่าน/เขียนตามลำดับ (sequential)
- ตัวอย่าง: keyboard, mouse, serial port, printer

## 10.2 วิธีการรับส่ง I/O (I/O Methods)

### 1. Programmed I/O (Polling)
```
CPU loop:
    ตรวจสอบ status register ของ device
    ถ้า ready → อ่าน/เขียนข้อมูล
    ถ้า not ready → loop ตรวจต่อไป (busy-wait)
```
- **ข้อดี**: ง่าย, latency ต่ำ
- **ข้อเสีย**: CPU เสียเวลา loop รอ ทำงานอื่นไม่ได้
- เหมาะกับ: device ตอบสนองเร็ว

### 2. Interrupt-Driven I/O ⭐
```
CPU ส่งคำสั่ง I/O → ทำงานอื่นต่อ
    ↕
Device ทำงาน (async)
    ↕ 
Device เสร็จ → ส่ง interrupt ให้ CPU
    ↕
CPU หยุดงาน → ISR (Interrupt Service Routine) → กลับทำงานต่อ
```
- **ข้อดี**: CPU ไม่ต้องรอ ทำงานได้เรื่อยๆ
- **ข้อเสีย**: มี interrupt overhead
- เหมาะกับ: device ส่วนใหญ่

### 3. DMA (Direct Memory Access) ⭐⭐
```
CPU → สั่ง DMA Controller (บอก: ที่อยู่ข้อมูล, ปริมาณ, ทิศทาง)
DMA Controller ← → Memory ← → Device (CPU ว่างทำงานอื่น)
DMA เสร็จ → ส่ง interrupt แจ้ง CPU
```
- **ข้อดี**: CPU เกือบไม่ต้องเกี่ยวข้องกับการถ่ายโอนข้อมูล
- **ข้อเสีย**: ต้องมี DMA Controller hardware
- เหมาะกับ: ข้อมูลปริมาณมาก (disk, network, sound card)

### สรุปเปรียบเทียบ
| วิธี | CPU Usage | Latency | ข้อมูลปริมาณ |
|------|-----------|---------|------------|
| Polling | 100% (busy) | ต่ำ | น้อย |
| Interrupt | ต่ำ | กลาง | กลาง |
| DMA | ต่ำมาก | กลาง | มาก |

## 10.3 Device Drivers

**Device Driver** = software ที่ OS ใช้สื่อสารกับ hardware

```
Application
    │ system call
    ▼
OS Kernel
    │
    ▼
Device Driver (software ใน kernel)
    │ I/O commands
    ▼
Hardware Device
```

- Driver เขียนโดย hardware manufacturer
- ต้อง install ให้ตรง OS version

## 10.4 Disk Structure (HDD)

```
           ┌──────────┐
           │ Platter  │  ← มีหลาย platters ซ้อนกัน
           │ ┌──────┐ │
           │ │Track │ │  ← Track: วงกลมบน platter
           │ │ ┌──┐ │ │
           │ │ │Se│ │ │  ← Sector: ส่วนหนึ่งของ track (~512 bytes)
           │ │ └──┘ │ │
           │ └──────┘ │
           └──────────┘
Cylinder = Track ตำแหน่งเดียวกันบนทุก platter
```

**เวลาในการเข้าถึงข้อมูล**:
- **Seek Time**: เวลาหัวอ่านเคลื่อนไปยัง track ที่ต้องการ (ช้าที่สุด ~5-10 ms)
- **Rotational Latency**: รอให้ disk หมุนมาที่ sector ที่ต้องการ
- **Transfer Time**: เวลาในการอ่าน/เขียน data จริงๆ

## 10.5 Disk Scheduling Algorithms

### FCFS (First Come First Served)
- ทำตามลำดับ request ที่มา
- ง่าย แต่อาจเคลื่อนหัวอ่านมากเกิน

### SSTF (Shortest Seek Time First)
- เลือก request ที่ใกล้หัวอ่านที่สุดก่อน
- ลด seek time แต่อาจเกิด starvation

### SCAN (Elevator Algorithm) ⭐
- หัวอ่านเคลื่อนไปทิศทางเดียว ให้บริการ requests ตามทาง แล้วกลับ
- เหมือนลิฟต์ขึ้น-ลง

### C-SCAN (Circular SCAN)
- เหมือน SCAN แต่ตอนกลับ ไม่ให้บริการ → วิ่งกลับตั้งต้นที่ปลายสุดทันที
- สม่ำเสมอกว่า SCAN

### LOOK / C-LOOK
- เหมือน SCAN / C-SCAN แต่ไม่วิ่งไปสุดปลาย → แค่ถึง request สุดท้าย

### สรุปเปรียบเทียบ
| Algorithm | Seek Distance | Fairness | ความซับซ้อน |
|-----------|--------------|----------|------------|
| FCFS | มาก | ดี | ต่ำ |
| SSTF | น้อย | อาจ starvation | ต่ำ |
| SCAN | กลาง | กลาง | กลาง |
| C-SCAN | กลาง | ดีกว่า SCAN | กลาง |
| LOOK | น้อยกว่า SCAN | กลาง | กลาง |

## 10.6 SSD (Solid State Drive)

**SSD** = ใช้ NAND Flash Memory ไม่มีชิ้นส่วนเคลื่อนที่

| | HDD | SSD |
|--|-----|-----|
| Storage | Magnetic platters | NAND Flash |
| Speed | ~100-200 MB/s | ~500 MB/s – 7 GB/s |
| Seek time | ~5-10 ms | ~0.1 ms |
| Noise | มี | ไม่มี |
| ทนกระแทก | ต่ำ | สูง |
| ราคา/GB | ถูก | แพงกว่า |
| การเขียน | ไม่จำกัด | จำกัด (wear) |

**Wear Leveling**: เทคนิคกระจายการเขียนให้ทั่วทุก cell เพื่อยืดอายุ SSD

---

## บทที่ 11
# 📁 File Systems

## 11.1 แนวคิดพื้นฐานของ File

**File** = ชุดข้อมูลที่มีชื่อ เก็บไว้ใน storage

### Attributes ของ File
- Name (ชื่อ), Extension (นามสกุล)
- Size (ขนาด), Type (ประเภท)
- Timestamps: Created, Modified, Accessed
- Permissions: read, write, execute
- Owner, Group

### ประเภทของ File
| ประเภท | คำอธิบาย | ตัวอย่าง |
|--------|---------|---------|
| Regular file | ไฟล์ข้อมูลปกติ | .txt, .jpg, .exe |
| Directory | โฟลเดอร์ (เก็บ list ของไฟล์) | /home, C:\Users |
| Symbolic Link | shortcut ชี้ไปไฟล์อื่น | .lnk (Windows) |
| Special file | device files (Unix/Linux) | /dev/sda |

### File Operations
- create, delete, open, close
- read, write, seek (random access), truncate
- rename, copy

### Access Methods
- **Sequential Access**: อ่าน/เขียนตามลำดับ (tape-style)
- **Random Access**: เข้าถึง byte ไหนก็ได้ (seek + read)
- **Index-based**: ใช้ index ค้นหาข้อมูล

## 11.2 Directory Structures

### Single-Level Directory
```
/ ─── file1, file2, file3, ...
```
- ทุกไฟล์อยู่ใน directory เดียว
- ง่ายสุด แต่ไม่เหมาะกับหลายผู้ใช้

### Two-Level Directory
```
/ ─── user1/ ─── file1, file2
    └── user2/ ─── file3, file4
```
- แต่ละ user มี directory ของตัวเอง

### Tree-Structured Directory ⭐
```
/ ─── home/
│       └── user1/
│               └── documents/
│                       └── report.txt
└── etc/
        └── config.txt
```
- แบบที่ใช้จริงใน Unix/Linux, Windows
- Path แบบ absolute และ relative

### Acyclic Graph Directory
- อนุญาตให้ file/directory มีหลาย parent (hard links, soft links)
- ระวัง dangling pointers เมื่อลบไฟล์

## 11.3 File System Implementation

### FAT (File Allocation Table) — Windows FAT16, FAT32
```
┌───────────────────────────────────┐
│           FAT Table               │
│  [0][1][2][3][4][5][6][7]...      │
│   -  -  5  EOF 6  3  EOF -        │
└───────────────────────────────────┘
ไฟล์ A เริ่มที่ cluster 2: 2 → 5 → 3 → EOF
```

- **FAT Table** เก็บ linked list ของ clusters
- ง่าย แต่ fragmentation สูง, ไม่มี security
- FAT32: ชื่อยาวสุด 255 chars, max file 4 GB
- exFAT: แก้ข้อจำกัด FAT32

### Inode-based (Unix/Linux Ext2/3/4) ⭐⭐
```
Directory:
  "report.txt" → inode #42

Inode #42:
  size, permissions, timestamps, owner
  direct blocks: [block 100, 101, 102, ...]
  single indirect: [block 500 → [block 200, 201, ...]]
  double indirect: [...]
  triple indirect: [...]
```

- **inode** = ข้อมูล metadata ของไฟล์ (ไม่รวมชื่อ)
- ชื่อไฟล์เก็บใน directory entry → ชี้ไป inode
- **Direct blocks**: ชี้ตรงไปที่ data blocks (~12 blocks)
- **Single Indirect**: block ที่เก็บ list ของ block numbers
- **Double/Triple Indirect**: ใช้กับไฟล์ขนาดใหญ่มาก

| | FAT | inode |
|--|-----|-------|
| ระบบ | Windows | Unix/Linux |
| Metadata | ใน FAT table | ใน inode |
| ประสิทธิภาพ | ปานกลาง | ดี |
| Security | น้อย | ดี (permissions) |

## 11.4 Disk Allocation Methods

### Contiguous Allocation
```
File A: [1][2][3][4]
File B: [7][8][9]
```
- จอง blocks ติดกัน
- **อ่านเร็ว** (sequential)
- ปัญหา: external fragmentation, ต้องรู้ขนาดล่วงหน้า

### Linked Allocation (= FAT)
```
File: [3] → [7] → [12] → [4] → null
```
- แต่ละ block เก็บ pointer ไป block ถัดไป
- ไม่มี external fragmentation
- ปัญหา: random access ช้า, pointer ชำรุดข้อมูลหาย

### Indexed Allocation ⭐
```
Index Block: [3, 7, 12, 4, 9]
             ↓  ↓   ↓  ↓  ↓
             (data blocks)
```
- มี index block เก็บ list ของ block numbers ของไฟล์
- รองรับ random access ดี
- inode ของ Unix คือรูปแบบหนึ่งของ indexed allocation

## 11.5 Free Space Management

### Bit Vector (Bitmap)
```
[1,1,0,1,0,0,1,1,0,...]
       ↑     ↑ ↑
    free   free free
```
- 1 bit ต่อ 1 block: 1 = ใช้, 0 = ว่าง
- หาบล็อคว่างเร็ว (bit operations)
- ต้องเก็บ bitmap ทั้งหมดใน memory

### Linked List
- เก็บ free blocks เป็น linked list
- ประหยัด memory แต่หาบล็อคว่างช้า

## 11.6 RAID (Redundant Array of Independent Disks)

**RAID** = ระบบที่นำ disk หลายตัวมาทำงานร่วมกันเพื่อเพิ่มประสิทธิภาพหรือ redundancy

### RAID 0 — Striping
```
Data: A1 A2 A3 A4 A5 A6
      ↓           ↓
Disk 0: A1, A3, A5
Disk 1: A2, A4, A6
```
- ข้อมูลกระจาย (stripe) บน disk หลายตัว
- **เร็วมาก** (อ่าน/เขียนพร้อมกัน)
- **ไม่มี redundancy** → disk เสียแม้ตัวเดียว ข้อมูลหาย
- ใช้สำหรับ: performance ที่ไม่ต้องการความน่าเชื่อถือ

### RAID 1 — Mirroring
```
Data: A1 A2 A3 A4
      ↓           ↓ (mirror)
Disk 0: A1, A2, A3, A4
Disk 1: A1, A2, A3, A4  (copy)
```
- ข้อมูลเหมือนกันทุก disk
- **ทนทาน** (disk เสียครึ่งนึงยังใช้ได้)
- **ราคาแพง** (ต้องใช้ disk 2x)
- อ่านเร็ว (อ่านได้จาก disk ไหนก็ได้) เขียนช้าลงเล็กน้อย

### RAID 5 — Distributed Parity ⭐⭐
```
Disk 0: A1, B1, C1, Dp
Disk 1: A2, B2, Cp, D1
Disk 2: A3, Bp, C2, D2
Disk 3: Ap, B3, C3, D3
(p = parity block)
```
- ข้อมูล + **parity กระจาย** บน disk ทุกตัว
- ทนได้ถ้า disk เสีย **1 ตัว** (สร้างข้อมูลคืนจาก parity)
- ต้องการ minimum **3 disks**
- **สมดุล**: ประสิทธิภาพดี + ความทนทาน + ประหยัดกว่า RAID 1

### RAID 6
- เหมือน RAID 5 แต่มี **2 parity blocks** → ทนได้ถ้า disk เสีย **2 ตัว**

### RAID 10 (1+0)
- RAID 1 + RAID 0: Mirror กลุ่มของ Striped disks
- ประสิทธิภาพสูง + ทนทาน แต่ราคาแพง

### สรุป RAID
| RAID | Min Disks | Redundancy | ประสิทธิภาพ | Storage Efficiency |
|------|-----------|-----------|------------|-------------------|
| 0 | 2 | ไม่มี | สูงมาก | 100% |
| 1 | 2 | ดี (N/2 disk) | อ่านดี/เขียนปกติ | 50% |
| 5 | 3 | ดี (1 disk) | ดี | (N-1)/N |
| 6 | 4 | ดีมาก (2 disks) | กลาง | (N-2)/N |
| 10 | 4 | ดีมาก | ดีมาก | 50% |

---

## Quick Reference
# 🎯 สรุปจุดสำคัญ Quick Reference

## สูตรและค่าที่ต้องจำ

### Amdahl's Law
```
Speedup = 1 / (S + (1-S)/N)
S = serial fraction, N = จำนวน core
```

### Performance Equation
```
Time/Program = (Instructions/Program) × CPI × (Time/Cycle)
```

### Memory Hierarchy (เร็ว → ช้า)
```
Registers → L1 → L2 → L3 → RAM → SSD → HDD → Network
```

## จุดที่ออกสอบบ่อย ⭐

### CPU & Architecture
- ✅ Von Neumann vs Harvard (จุดต่าง: shared vs separate memory)
- ✅ FDE Cycle ลำดับ 4 ขั้นตอน
- ✅ Pep/9: registers NZVC, addressing modes 8 แบบ, I/O address 0xFC15/0xFC16
- ✅ CISC vs RISC
- ✅ Big Endian: byte สำคัญอยู่ address ต่ำ

### OS & Processes
- ✅ Process States 5 สถานะ และ transitions
- ✅ PCB เก็บอะไร
- ✅ Scheduling: FCFS (convoy), SJF (optimal avg wait), RR (time quantum), Priority (starvation)
- ✅ Context Switch คืออะไร

### Threads & Concurrency
- ✅ Thread vs Process (shared memory)
- ✅ Amdahl's Law คำนวณได้
- ✅ Race Condition ตัวอย่าง
- ✅ Mutex vs Semaphore
- ✅ Deadlock 4 เงื่อนไข (Mutual Exclusion, Hold&Wait, No Preemption, Circular Wait)

### Memory
- ✅ Virtual Memory = abstraction layer
- ✅ Paging: page → frame via page table
- ✅ TLB: cache ของ page table
- ✅ Page Replacement: FIFO (Belady's anomaly), LRU, Optimal
- ✅ Thrashing: สาเหตุและผล
- ✅ Cache: Hit/Miss, Temporal/Spatial Locality

### I/O & Storage
- ✅ Polling vs Interrupt vs DMA
- ✅ Disk timing: Seek > Rotational > Transfer
- ✅ Disk Scheduling: SSTF ลด seek time, SCAN/C-SCAN สม่ำเสมอ
- ✅ SSD: NAND Flash, wear leveling

### File Systems
- ✅ FAT: linked list of clusters
- ✅ inode: metadata + direct/indirect blocks
- ✅ RAID 0 (ไม่มี redundancy), RAID 1 (mirror), RAID 5 (parity), RAID 6 (2 parity)
- ✅ Fragmentation: Internal (จอง > ใช้), External (blocks กระจาย)

## ตารางเปรียบเทียบสำคัญ

### Scheduling Algorithms
| | FCFS | SJF | RR | Priority |
|--|------|-----|----|---------|
| Preemptive | ไม่ | ได้ | ใช่ | ได้ |
| Best for | Batch | Batch | Interactive | Real-time |
| Problem | Convoy | Need burst time | Quantum size | Starvation |

### Page Replacement
| | FIFO | LRU | Optimal |
|--|------|-----|---------|
| ง่าย | ✅ | ❌ | ❌ |
| ประสิทธิภาพ | ต่ำ | ดี | ดีที่สุด |
| Belady's Anomaly | ✅ เกิดได้ | ❌ | ❌ |
| ทำได้จริง | ✅ | ✅ | ❌ (ต้องรู้อนาคต) |

### I/O Methods
| | Polling | Interrupt | DMA |
|--|---------|-----------|-----|
| CPU Usage | 100% | ต่ำ | ต่ำมาก |
| ความซับซ้อน | ต่ำ | กลาง | สูง |
| เหมาะกับ | device เร็ว | ทั่วไป | ข้อมูลมาก |

### RAID Levels
| | RAID 0 | RAID 1 | RAID 5 | RAID 10 |
|--|--------|--------|--------|---------|
| Redundancy | ไม่มี | ดี | ดี | ดีมาก |
| Speed | สูงสุด | Read ดี | ดี | ดีมาก |
| Cost | ต่ำ | แพง | ปานกลาง | แพงมาก |

---

## 💡 Tips สำหรับการสอบ

1. **Pep/9**: จำ I/O address 0xFC15 (input), 0xFC16 (output) และ addressing modes ทั้ง 8
2. **Amdahl's Law**: ฝึกคำนวณ speedup ให้คล่อง
3. **Deadlock**: จำ 4 เงื่อนไขครบทุกข้อ
4. **RAID**: จำว่า RAID 0 = ไม่มี redundancy, RAID 1 = mirror, RAID 5 = parity กระจาย
5. **Page Replacement**: Optimal ดีสุดแต่ทำไม่ได้จริง, LRU ใกล้เคียงสุด
6. **Virtual Memory**: เข้าใจ flow: virtual address → TLB → Page Table → Physical address
7. **FDE Cycle**: Fetch ใช้ PC, Decode ใช้ IR, Execute ใช้ ALU

---

*สรุปโดยครอบคลุมเนื้อหา INT131 ทั้ง 10 บท | เตรียมสอบให้ได้ 80%+*
