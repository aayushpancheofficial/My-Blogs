# MICROPROCESSOR 


## Unit I: 8085, 8088 & Computer Architecture

### Question 1: Compare 8085 and 8088 microprocessors. [8 Marks]

**Introduction**

* **8085:** Introduced by Intel in ==yellow: 1976 ==; it is an ==yellow: 8-bit microprocessor == designed for general-purpose control applications.
* **8088:** Introduced by Intel in ==yellow: 1979 ==; it is a ==yellow: 16-bit microprocessor == with an ==yellow: 8-bit external data bus ==, famously used in early IBM PCs.

**Comparison Table**

| S.No | Parameter | 8085 Microprocessor | 8088 Microprocessor |
| --- | --- | --- | --- |
| **1** | **Processor Size** | ==yellow: 8-bit == microprocessor | ==yellow: 16-bit == microprocessor |
| **2** | **Data Bus** | ==yellow: 8-bit == | ==yellow: 8-bit external ==, 16-bit internal |
| **3** | **Address Bus** | ==yellow: 16-bit == ($A_0 - A_{15}$) | ==yellow: 20-bit == ($A_0 - A_{19}$) |
| **4** | **Memory Capacity** | ==yellow: 64 KB == ($2^{16}$ bytes) | ==yellow: 1 MB == ($2^{20}$ bytes) |
| **5** | **Clock Speed** | 3 MHz – 6 MHz | 5 MHz – 10 MHz |
| **6** | **Architecture** | Accumulator-based | Register-based (==yellow: BIU & EU ==) |
| **7** | **Instruction Queue** | No instruction queue | ==yellow: 4-byte prefetch queue == |
| **8** | **Pipelining** | Not supported (Fetch $\rightarrow$ Execute) | ==yellow: Supported == (parallel Fetch & Execute) |
| **9** | **Memory Segmentation** | Not supported (Flat 64 KB) | ==yellow: Supported == (4 segments of 64 KB) |
| **10** | **Operating Modes** | Single mode only | Two modes (==yellow: Minimum & Maximum ==) |
| **11** | **Multiprocessing** | Not supported | Supported (supports ==yellow: 8087 coprocessor ==) |
| **12** | **Flag Register** | ==yellow: 5 flags == (`S, Z, AC, P, CY`) | ==yellow: 9 flags == (6 status + 3 control) |
| **13** | **Pin Count** | 40 pins (DIP) | 40 pins (DIP) |

**Key Architectural Differences**

* **Pipelining:** 8088 splits execution into ==yellow: BIU == and ==yellow: EU == working in parallel using a 4-byte queue, making it faster than 8085.
* **Memory Segmentation:** 8088 divides 1 MB memory into ==yellow: Code, Data, Stack, and Extra segments ==, whereas 8085 uses linear unsegmented memory.
* **Math Coprocessor:** 8088 supports the ==yellow: 8087 math coprocessor == for floating-point operations, while 8085 does not.

---

### Question 2: Differentiate Harvard architecture and Princeton/Von Neumann architecture. Explain with a diagram. [8 Marks]

**Introduction**

* Computer architectures define how the ==yellow: CPU == communicates with ==yellow: Memory == to fetch instructions and read/write data.

**1. Princeton (Von Neumann) Architecture**

* **Single Shared Memory:** Both program instructions and data reside in the ==yellow: same main memory ==.
* **Common Bus:** Uses a ==yellow: single shared bus == (Address + Data) for both instructions and data.
* **Sequential Execution:** Cannot fetch an instruction and access data simultaneously, causing the ==yellow: Von Neumann Bottleneck ==.
* **Applications:** Used in general-purpose computers (desktops, laptops, ==yellow: 8085, 8086 ==).

```text
  ┌─────────────────────────┐                 ┌─────────────────────────┐
  │           CPU           │ ◄─ Address Bus ─│      SHARED MEMORY      │
  │  (Control Unit + ALU)   │ ◄── Data Bus ──►│  (Instructions + Data)  │
  └─────────────────────────┘                 └─────────────────────────┘

```

**2. Harvard Architecture**

* **Separate Memories:** Instructions and data are stored in ==yellow: two physically separate memories == (Program Memory & Data Memory).
* **Separate Buses:** Uses ==yellow: two independent bus systems == (Instruction Bus and Data Bus).
* **Parallel Execution:** CPU fetches the next instruction and accesses data ==yellow: simultaneously ==, giving much higher speed.
* **Applications:** Widely used in microcontrollers (==yellow: 8051, PIC, AVR ==) and Digital Signal Processors (DSPs).

```text
  ┌─────────────────────┐                         ┌─────────────────────────┐
  │    INSTRUCTION      │ ◄─── Instruction Bus ───│                         │
  │       MEMORY        │                         │           CPU           │
  └─────────────────────┘                         │  (Control Unit + ALU)   │
  ┌─────────────────────┐                         │                         │
  │     DATA MEMORY     │ ◄────── Data Bus ──────►│                         │
  └─────────────────────┘                         └─────────────────────────┘

```

**3. Comparison Table**

| S.No | Feature | Princeton (Von Neumann) | Harvard Architecture |
| --- | --- | --- | --- |
| **1** | **Memory Structure** | ==yellow: Single shared memory == for code & data | ==yellow: Separate memories == for code & data |
| **2** | **Bus System** | ==yellow: Single common bus == | ==yellow: Separate buses == for code & data |
| **3** | **Instruction & Data Access** | ==yellow: Sequential == (one at a time) | ==yellow: Simultaneous == (in parallel) |
| **4** | **Execution Speed** | Slower (Von Neumann bottleneck) | ==yellow: Faster == (parallel fetch & data access) |
| **5** | **Hardware Complexity** | Simple design, fewer pins | Complex design, more pins |
| **6** | **Cost** | Cheaper | More expensive |
| **7** | **Memory Utilization** | Flexible (shared space) | Fixed partition (can waste space) |
| **8** | **Applications** | Desktops, laptops (8085, 8086) | Microcontrollers (8051, AVR), DSPs |

---

### Question 3: Draw and explain the internal architecture/block diagram of the 8085 microprocessor. [8 Marks]

**Introduction**

* Intel 8085 is an ==yellow: 8-bit microprocessor == with an ==yellow: 8-bit data bus ==, ==yellow: 16-bit address bus ==, and ==yellow: 64 KB == memory capacity operating on ==yellow: +5V DC ==.

**Internal Block Diagram of 8085**

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │                      8-BIT INTERNAL DATA BUS                        │
  └───▲──────────▲───────────▲──────────────▲─────────────▲─────────▲───┘
      │          │           │              │             │         │
      ▼          ▼           ▼              ▼             ▼         ▼
  ┌───────┐  ┌───────┐  ┌─────────┐  ┌─────────────┐  ┌───────┐ ┌───────┐
  │  ACC  │  │ TEMP  │  │  FLAG   │  │ INSTRUCTION │  │  B, C │ │  W, Z │
  │  (A)  │  │  REG  │  │  REG    │  │  REGISTER   │  │  D, E │ │ (Temp)│
  └───┬───┘  └───┬───┘  └────▲────┘  └──────┬──────┘  │  H, L │ └───────┘
      │          │           │              ▼         │  SP   │
      ▼          ▼           │       ┌─────────────┐  │  PC   │
  ┌───────────────────┐      │       │ INSTRUCTION │  └───┬───┘
  │        ALU        │──────┘       │   DECODER   │      │
  └───────────────────┘              └──────┬──────┘      ▼
                                            ▼       ┌───────────┐
  ┌───────────────────┐              ┌─────────────┐│ ADDR/DATA │
  │ INTERRUPT CONTROL │◄────────────►│  TIMING &   ││  BUFFERS  │
  ├───────────────────┤              │   CONTROL   │└─────┬─────┘
  │ SERIAL I/O CONTROL│◄────────────►│    UNIT     │      ▼
  └───────────────────┘              └─────────────┘ [A15-A8, AD7-AD0]

```

**Functional Blocks of 8085**

* **Arithmetic and Logic Unit (ALU):** Performs 8-bit ==yellow: arithmetic == (`ADD, SUB`) and ==yellow: logical == (`AND, OR, XOR, CMP`) operations using Accumulator and Temporary Register.
* **Accumulator (`A`):** An ==yellow: 8-bit register == directly connected to ALU that holds one operand and stores the ==yellow: final result ==.
* **Flag Register:** An 8-bit register with ==yellow: 5 active flags == (`S` Sign, `Z` Zero, `AC` Auxiliary Carry, `P` Parity, `CY` Carry) that reflect ALU result status.
* **Register Array:**
* **General Purpose Registers:** Six 8-bit registers (`B, C, D, E, H, L`) used individually or as 16-bit pairs (`BC, DE, HL`).
* **Program Counter (`PC`):** ==yellow: 16-bit register == holding the address of the ==yellow: next instruction == to be fetched.
* **Stack Pointer (`SP`):** ==yellow: 16-bit register == pointing to the top of the ==yellow: Stack == in RAM (LIFO).


* **Instruction Register & Decoder:** ==yellow: IR == receives the fetched opcode; ==yellow: Decoder == decodes it and informs the Timing & Control Unit.
* **Timing & Control Unit:** Generates clock (`CLK OUT`), control (`RD, WR, ALE`), and status (`IO/M, S0, S1`) signals to synchronize all operations.
* **Interrupt Control:** Handles ==yellow: 5 hardware interrupts == (`TRAP` highest, `RST 7.5`, `RST 6.5`, `RST 5.5`, `INTR` lowest) plus `INTA`.
* **Serial I/O Control:** Manages 1-bit serial communication via ==yellow: `SID` == (Serial Input Data) and ==yellow: `SOD` == (Serial Output Data).
* **Address & Address/Data Buffers:** ==yellow: `A15–A8` == carries upper 8-bit address; ==yellow: `AD7–AD0` == is multiplexed to carry lower address (`A7–A0`) first and data (`D7–D0`) later.

---

### Question 4: Draw and explain a general microprocessor-based system with a suitable application. [8 Marks]

**Introduction**

* A ==yellow: microprocessor-based system == is a complete digital computing system combining a ==yellow: Microprocessor (CPU) ==, ==yellow: Memory ==, and ==yellow: Input/Output (I/O) devices == connected via a ==yellow: System Bus ==.

**Block Diagram**

```text
  ┌───────────────┐       ┌─────────────────────────┐       ┌────────────────┐
  │  INPUT UNIT   │──────►│     MICROPROCESSOR      │──────►│  OUTPUT UNIT   │
  │(Keyboard,ADC) │       │     (ALU + CU + Regs)   │       │(Display, Motor)│
  └───────────────┘       └────────────▲────────────┘       └────────────────┘
                                       │
             ┌─────────────────────────┼─────────────────────────┐
             │          SYSTEM BUS (Address, Data, Control)      │
             ▼                                                   ▼
  ┌─────────────────────┐                             ┌─────────────────────┐
  │    ROM (Program)    │                             │     RAM (Data)      │
  └─────────────────────┘                             └─────────────────────┘

```

**Main Components**

* **Microprocessor (CPU):** The ==yellow: brain == of the system (e.g., 8085, 8086) that fetches, decodes, and executes instructions using ==yellow: ALU, Control Unit, and Registers ==.
* **Memory Unit:**
* ==yellow: ROM == (Non-volatile): Permanently stores system boot programs and firmware.
* ==yellow: RAM == (Volatile): Temporarily stores user data, variables, and intermediate results.


* **Input Unit:** Converts real-world physical signals into binary form for the CPU (e.g., Keyboard, sensors, ==yellow: ADC ==).
* **Output Unit:** Converts binary results from the CPU into physical actions or human-readable form (e.g., LCD display, relays, motors, ==yellow: DAC ==).
* **System Bus:**
* ==yellow: Address Bus == (Unidirectional): Carries memory/I/O addresses from CPU.
* ==yellow: Data Bus == (Bidirectional): Transfers binary data between CPU, memory, and I/O.
* ==yellow: Control Bus ==: Carries synchronization signals (`RD, WR, CLOCK, RESET`).



**Suitable Application: Automatic Temperature Controller**

* **Input:** A ==yellow: Temperature Sensor (LM35) == reads room temperature and sends an analog voltage to an ==yellow: ADC ==, converting it to digital data for the CPU.
* **Processing:** The ==yellow: Microprocessor == compares the measured temperature with a preset threshold stored in ROM/RAM.
* **Output:** If temperature exceeds the threshold, the CPU turns ==yellow: ON the Cooling Fan/AC ==; otherwise, it turns ==yellow: OFF the Fan/AC == and shows the value on an LCD.

---

### Question 5: Explain microprocessor pin functions and pin diagram of 8085 (with focus on control pins). [8 Marks]

**Introduction**

* Intel ==yellow: 8085 == is a ==yellow: 40-pin DIP == (Dual In-line Package) microprocessor operating on ==yellow: +5V DC == and ==yellow: 3 MHz == clock frequency.

**Pin Diagram of Intel 8085 (40-Pin DIP)**

```text
                ┌─────── U ───────┐
         X1  ──►│ 1            40 │◄── VCC (+5V)
         X2  ──►│ 2            39 │──► HOLD
  RESET OUT  ◄──│ 3            38 │◄── HLDA
        SOD  ◄──│ 4            37 │──► CLK (OUT)
        SID  ──►│ 5            36 │◄── RESET IN
       TRAP  ──►│ 6            35 │◄── READY
    RST 7.5  ──►│ 7            34 │──► IO/M
    RST 6.5  ──►│ 8            33 │──► S1
    RST 5.5  ──►│ 9            32 │──► RD
       INTR  ──►│ 10   8085    31 │──► WR
       INTA  ◄──│ 11           30 │──► ALE
        AD0 ◄──►│ 12           29 │──► S0
        AD1 ◄──►│ 13           28 │──► A15
        AD2 ◄──►│ 14           27 │──► A14
        AD3 ◄──►│ 15           26 │──► A13
        AD4 ◄──►│ 16           25 │──► A12
        AD5 ◄──►│ 17           24 │──► A11
        AD6 ◄──►│ 18           23 │──► A10
        AD7 ◄──►│ 19           22 │──► A9
        VSS  ──►│ 20           21 │──► A8
                └─────────────────┘

```

**Pin Functions (Group-Wise)**

* **1. Control & Status Signals (Most Important):**
* ==yellow: `ALE` (Address Latch Enable – Pin 30) ==: Active-high output. `ALE = 1` means `AD0–AD7` carry ==yellow: lower address == (`A0–A7`); `ALE = 0` means they carry ==yellow: data == (`D0–D7`).
* ==yellow: `RD` (Read – Pin 32) ==: Active-low (`0`) output indicating CPU is ==yellow: reading data == from memory or I/O.
* ==yellow: `WR` (Write – Pin 31) ==: Active-low (`0`) output indicating CPU is ==yellow: writing data == to memory or I/O.
* ==yellow: `IO/M` (Pin 34) ==: `0` = ==yellow: Memory operation ==; `1` = ==yellow: I/O operation ==.
* ==yellow: `S0, S1` (Pins 29, 33) ==: Status pins showing machine cycle (`00` Halt, `01` Write, `10` Read, `11` Opcode Fetch).
* ==yellow: `READY` (Pin 35) ==: Synchronizes slow peripherals; if `READY = 0`, CPU enters a ==yellow: Wait State ==.


* **2. Address & Data Bus Pins:**
* ==yellow: `A8 – A15` ==: Unidirectional higher-order address bus.
* ==yellow: `AD0 – AD7` ==: Bidirectional multiplexed lower address/data bus.


* **3. Power & Clock Pins:**
* ==yellow: `VCC` (+5V) & `VSS` (GND) ==: Power supply pins.
* ==yellow: `X1, X2` & `CLK OUT` ==: Crystal oscillator inputs (6 MHz) and system clock output (3 MHz).
* ==yellow: `RESET IN` & `RESET OUT` ==: `RESET IN = 0` resets `PC = 0000H`; `RESET OUT` resets external chips.


* **4. Interrupt & DMA Pins:**
* ==yellow: Interrupts ==: `TRAP` (non-maskable, highest priority), `RST 7.5, 6.5, 5.5`, `INTR`, and `INTA` (acknowledge).
* ==yellow: DMA ==: `HOLD` (external bus request) and `HLDA` (CPU hold acknowledge).


* **5. Serial I/O Pins:**
* ==yellow: `SID` & `SOD` ==: Serial Input Data and Serial Output Data for 1-bit serial transfer.



---

## Unit II: 8086 Architecture and Instruction Set

### Question 1: Draw and explain the 8086 architecture. Describe the BIU and EU, and explain how they support pipelining. [8 Marks]

**Introduction**

* Intel 8086 is a ==yellow: 16-bit microprocessor == with a ==yellow: 16-bit data bus ==, ==yellow: 20-bit address bus == (==yellow: 1 MB == memory), divided into ==yellow: BIU == and ==yellow: EU ==.

**Block Diagram of 8086**

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │                      BUS INTERFACE UNIT (BIU)                       │
  │   [ CS ]   [ DS ]   [ SS ]   [ ES ]   [ IP ] ──► [ 20-BIT ADDER ]   │
  │                                                         │           │
  │   [ EXTERNAL BUS CONTROL ] ◄────────────────────────────┘           │
  │              │                                                      │
  │              ▼                                                      │
  │   [ 6-BYTE INSTRUCTION PREFETCH QUEUE (FIFO) ]                      │
  └──────────────┼──────────────────────────────────────────────────────┘
                 ▼
  ┌──────────────┼──────────────────────────────────────────────────────┐
  │              ▼          EXECUTION UNIT (EU)                         │
  │   [ INSTRUCTION DECODER ] ──► [ CONTROL SYSTEM ]                    │
  │                                       │                             │
  │   [ GENERAL REGISTERS: AX, BX, CX, DX, SP, BP, SI, DI ]             │
  │              │                        ▼                             │
  │              └──────────────► [ 16-BIT ALU ] ◄──► [ FLAG REGISTER ] │
  └─────────────────────────────────────────────────────────────────────┘

```

**1. Bus Interface Unit (BIU)**

* Handles all external bus transfers (instruction fetch, memory/I/O read & write).
* **Segment Registers (`CS, DS, SS, ES`):** Four 16-bit registers holding segment base addresses.
* **Instruction Pointer (`IP`):** 16-bit register holding the offset of the next instruction.
* **20-Bit Address Adder:** Calculates physical address using $(\text{Segment} \times 10\text{H}) + \text{Offset}$.
* **6-Byte Instruction Queue:** ==yellow: FIFO buffer == storing up to ==yellow: 6 bytes == of prefetched instructions.

**2. Execution Unit (EU)**

* Decodes and executes instructions from the BIU queue (no direct external bus connection).
* **Control System & Decoder:** Decodes fetched opcodes and generates internal control signals.
* **16-Bit ALU:** Executes arithmetic and logical operations.
* **Registers:** Four 16-bit general registers (`AX, BX, CX, DX`), four pointer/index registers (`SP, BP, SI, DI`), and a ==yellow: 16-bit Flag Register == (==yellow: 9 active flags ==).

**3. How BIU and EU Support Pipelining**

* **Parallel Operation:** BIU and EU operate ==yellow: independently and simultaneously ==.
* **Prefetching:** While EU executes the current instruction, BIU uses the free bus to prefetch up to ==yellow: 6 bytes == of upcoming instructions into the queue.
* **Zero Fetch Delay:** EU immediately picks the next instruction from the queue without waiting for memory access, achieving ==yellow: 2-stage pipelining ==. (On a `JMP`/`CALL`, the queue is flushed and refilled from the new address).

---

### Question 2: Explain memory segmentation in 8086. Describe segment registers and calculate the physical address from a segment and offset. [8 Marks]

**1. Memory Segmentation**

* **Definition:** Dividing the ==yellow: 1 MB == physical memory of 8086 into logical blocks called ==yellow: Segments ==.
* **Purpose:** Allows ==yellow: 16-bit registers == to generate a ==yellow: 20-bit physical address == to access 1 MB memory.
* **Segment Size:** Maximum size of each segment is ==yellow: 64 KB == ($2^{16}$ bytes), and minimum size is ==yellow: 16 bytes ==.

**2. Four Segment Registers (16-Bit)**

* ==yellow: `CS` (Code Segment) ==: Holds starting address of executable program code (paired with `IP`).
* ==yellow: `DS` (Data Segment) ==: Holds starting address of program variables/data (paired with `BX, SI, DI`).
* ==yellow: `SS` (Stack Segment) ==: Holds starting address of stack memory (paired with `SP, BP`).
* ==yellow: `ES` (Extra Segment) ==: Holds starting address of extra data segment, mainly for string operations (paired with `DI`).

**3. Physical Address Calculation & Example**

* **Formula:**

$$\text{Physical Address (20-bit)} = (\text{Segment Register} \times 10\text{H}) + \text{Offset}$$


* **Solved Example:** Given `CS = 348AH` and `IP = 4214H`:
1. Multiply Segment by $10\text{H}$ (shift left by 1 hex digit): $348\text{AH} \times 10\text{H} = 348\text{A}0\text{H}$
2. Add Offset: $348\text{A}0\text{H} + 4214\text{H} =$ ==yellow: `38AB4H` ==



**4. Advantages**

* Enables 1 MB addressing with 16-bit registers, supports ==yellow: program relocatability ==, separates code/data/stack cleanly, and prevents accidental data overwriting.

---

### Question 3: What are assembler directives? Explain directives such as `EVEN` (`EVENT`), `LENGTH`, `PTR`, `ASSUME`, and `EQU`. [8 Marks]

**Introduction**

* ==yellow: Assembler directives == (pseudo-instructions) are commands given to the ==yellow: Assembler == (MASM/TASM) to control code translation, memory allocation, and constants. They ==yellow: do not generate machine code ==.

**Key Assembler Directives**

* **1. `EVEN` (Align on Even Address — often misprinted as `EVENT`):**
* Advances the location counter to the ==yellow: next even address == if currently odd.
* **Why:** 8086 reads a 16-bit word from an even address in ==yellow: 1 bus cycle == instead of 2, improving speed.
* *Example:* `EVEN` placed before `ARR DW 10 DUP(0)`.


* **2. `LENGTH`:**
* Returns the ==yellow: total number of elements == in an array defined using the `DUP` operator (returns `1` if `DUP` is not used).
* *Example:* `ARR DW 10 DUP(0)` $\rightarrow$ `MOV CX, LENGTH ARR` loads `CX = 10`.


* **3. `PTR` (Pointer / Type Override):**
* Explicitly defines the ==yellow: operand size == (`BYTE`, `WORD`, `DWORD`) when ambiguous.
* *Example:* `MOV BYTE PTR [BX], 05H` (stores 8-bit byte) vs `MOV WORD PTR [BX], 05H` (stores 16-bit word).


* **4. `ASSUME`:**
* Maps user-defined ==yellow: segment names == to the physical segment registers (`CS, DS, SS, ES`) for the assembler.
* *Example:* `ASSUME CS:CODE_SEG, DS:DATA_SEG`


* **5. `EQU` (Equate):**
* Assigns a ==yellow: constant value or expression == to a symbolic name without occupying memory.
* *Example:* `MAX EQU 50` $\rightarrow$ `MOV CX, MAX` loads `CX = 50`.



---

### Question 4: Explain 8086 instruction types, with examples of arithmetic, logic, jump, shift, rotate, and string instructions. [8 Marks]

**Introduction**

* The 8086 instruction set is grouped by operation type, where each instruction consists of an ==yellow: Opcode == and ==yellow: Operands ==.

**Instruction Categories with Examples**

* **1. Data Transfer Instructions:** Copy data between registers, memory, and I/O without changing flags.
* *Examples:* `MOV AX, BX` (copy `BX` to `AX`), `PUSH AX`, `POP BX`, `IN AL, 60H`.


* **2. Arithmetic Instructions:** Perform math operations and update status flags (`CF, ZF, SF, OF`).
* *Examples:* `ADD AX, BX` ($AX \leftarrow AX + BX$), `SUB AL, 05H`, `MUL BL` ($AX \leftarrow AL \times BL$), `INC CX`.


* **3. Logical Instructions:** Perform bit-by-bit Boolean operations and comparisons.
* *Examples:* `AND AL, 0FH` (bit masking), `OR AX, BX`, `XOR AX, AX` (clears `AX`), `NOT BL`, `CMP AL, 10H` (compares without altering `AL`).


* **4. Shift Instructions:** Move bits left/right; vacated bits fill with `0` (logical) or sign bit (arithmetic), shifted bit goes to ==yellow: `CF` ==.
* *Examples:* `SHL AL, 1` (shift left = multiply by 2), `SHR BX, 1` (shift right = unsigned divide by 2), `SAR AL, 1` (signed divide by 2).


* **5. Rotate Instructions:** Circularly rotate bits left/right so ==yellow: no bits are lost ==.
* *Examples:* `ROL AL, 1` (rotate left), `ROR BX, 1` (rotate right), `RCL AL, 1` (rotate left through `CF`), `RCR AL, 1` (rotate right through `CF`).


* **6. Jump / Branch Instructions:** Alter program execution flow for loops and conditions.
* *Examples:* `JMP LABEL` (unconditional jump), `JZ LABEL` (jump if `ZF = 1`), `JNZ LABEL` (jump if `ZF = 0`), `LOOP NEXT` (decrements `CX` and jumps if `CX ≠ 0`).


* **7. String Instructions:** Process consecutive memory blocks using ==yellow: `SI` == (source in `DS`) and ==yellow: `DI` == (destination in `ES`), often with ==yellow: `REP` == prefix.
* *Examples:* `MOVSB` (copy byte `[DS:SI]` to `[ES:DI]`), `CMPSB` (compare bytes), `SCASB` (scan byte with `AL`), `REP MOVSB` (repeat copy `CX` times).



---

## Unit III: Interrupts and Timing Diagrams

### Question 1: Explain 8086 interrupts, interrupt types, and the Interrupt Vector Table (IVT). Describe the interrupt procedure. [8 Marks]

**1. What is an Interrupt?**

* An ==yellow: interrupt == is a signal that temporarily halts the main program execution so the CPU can execute a special subroutine called an ==yellow: Interrupt Service Routine (ISR) ==.

**2. Types of 8086 Interrupts (256 Total: `INT 00H` to `INT FFH`)**

* **Hardware Interrupts (External):** Triggered via external pins:
* ==yellow: `NMI` (Non-Maskable Interrupt) ==: Edge-triggered, cannot be disabled by software, fixed at ==yellow: Type 2 ==.
* ==yellow: `INTR` (Maskable Interrupt) ==: Level-triggered, can be enabled/disabled using `STI`/`CLI` (`IF` flag).


* **Software Interrupts (Internal):** Triggered by instructions in code (`INT n`, where `n = 00H` to `FFH`), e.g., `INT 21H` (DOS interrupt).
* **Dedicated / Predefined Interrupts (`Type 0 – Type 4`):**
* `Type 0`: Divide by Zero (`DIV` overflow)
* `Type 1`: Single Step (`TF = 1` for debugging)
* `Type 2`: Non-Maskable Interrupt (`NMI`)
* `Type 3`: Breakpoint (`INT 3`)
* `Type 4`: Overflow (`INTO` when `OF = 1`)



**3. Interrupt Vector Table (IVT)**

* **Location & Size:** Located in the first ==yellow: 1 KB == of RAM (`00000H` to `003FFH`).
* **Structure:** Stores ==yellow: 256 interrupt vectors ==, each occupying ==yellow: 4 bytes == (2 bytes for ==yellow: `IP` offset == + 2 bytes for ==yellow: `CS` base ==).
* **Address Formula:** $\text{IVT Starting Address} = \text{Interrupt Type } (n) \times 4$.

```text
  Memory Address        IVT Entry (4 Bytes per Interrupt Type)
  00000H – 00003H  ──►  Type 0 (Divide by Zero)  [ IP (2B) | CS (2B) ]
  00004H – 00007H  ──►  Type 1 (Single Step)     [ IP (2B) | CS (2B) ]
  00008H – 0000BH  ──►  Type 2 (NMI)             [ IP (2B) | CS (2B) ]
        ...                        ...
  003FCH – 003FFH  ──►  Type 255 (User Defined)  [ IP (2B) | CS (2B) ]

```

**4. Step-by-Step Interrupt Procedure**

1. CPU finishes the current instruction and pushes the ==yellow: Flag Register == onto the Stack.
2. Clears ==yellow: `IF = 0` == (disables further `INTR`) and ==yellow: `TF = 0` ==.
3. Pushes current ==yellow: `CS` == and ==yellow: `IP` == (return address) onto the Stack.
4. Multiplies interrupt type $n \times 4$ to fetch the new `IP` and `CS` of the ==yellow: ISR == from the IVT.
5. Executes the ISR; at the end, ==yellow: `IRET` == pops `IP`, `CS`, and `Flags` back from the Stack to resume the main program.

---

### Question 2: Draw and explain the 8086 minimum-mode timing diagram for a read or write cycle. [8 Marks]

**Introduction**

* In ==yellow: Minimum Mode == (`MN/MX = 1`), the 8086 directly generates all bus control signals (`ALE, RD, WR, M/IO, DT/R, DEN`).
* One bus cycle takes ==yellow: 4 clock cycles (`T1, T2, T3, T4`) ==, plus wait states (`Tw`) if `READY = 0`.

**Timing Diagram: 8086 Minimum-Mode Memory Read Cycle**

```text
  CLK     ──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐
            └──┘  └──┘  └──┘  └──┘  └──
            │ T1  │ T2  │ T3  │ T4  │

  ALE     ──┐     ┌────────────────────
            └─────┘
  A19-A16 ──┬─────────────────┬────────
            │  Valid Address  │ Status
  AD15-AD0──┼─────┼───────────┼────┬───
            │Addr │   Float   │Data│
  M/IO    ──┼─────────────────┼────────
            │  1 (Memory)     │
  RD      ────────┐           ┌────────
                  └───────────┘ (Active Low)
  DT/R    ──┐                 ┌────────
            └─────────────────┘ (0 = Receive)
  DEN     ────────┐           ┌────────
                  └───────────┘ (Active Low)

```

**Clock-by-Clock Explanation (Read Cycle)**

* **T1 State (Address Phase):**
* `ALE` goes ==yellow: HIGH (`1`) == to latch the lower address (`A0–A15`) from multiplexed `AD0–AD15`.
* `A16–A19` carry upper address bits; ==yellow: `M/IO = 1` == (for Memory) and ==yellow: `DT/R = 0` == (Data Receive).


* **T2 State (Bus Turnaround & Read Start):**
* `ALE` goes `0`; `AD0–AD15` switch from address to high-impedance (float) state to receive data.
* ==yellow: `RD` goes LOW (`0`) == and ==yellow: `DEN` goes LOW (`0`) == to enable external transceivers.


* **T3 State (Data Transfer):**
* Addressed memory places valid ==yellow: 16-bit data == onto `AD0–AD15` (if memory is slow, `READY = 0` inserts wait state `Tw`).


* **T4 State (Cycle Completion):**
* CPU samples data from `AD0–AD15` at the end of `T3`/start of `T4`.
* `RD` and `DEN` go back ==yellow: HIGH (`1`) ==, completing the read cycle.



*(Note: For a **Write Cycle**, `DT/R = 1` (Transmit), CPU places valid data on `AD0–AD15` from `T2` to `T4`, and ==yellow: `WR` goes LOW (`0`) == during `T2–T3` instead of `RD`.)*

---

### Question 3: Explain the role of the stack in calling and returning from a subroutine. [8 Marks]

**1. What is the Stack in 8086?**

* The ==yellow: Stack == is a ==yellow: LIFO (Last-In, First-Out) == read/write memory block inside the ==yellow: Stack Segment (`SS`) ==, pointed to by the ==yellow: Stack Pointer (`SP`) ==.
* In 8086, the stack grows ==yellow: downward == (towards lower memory addresses): `PUSH` decrements `SP` by 2, and `POP` increments `SP` by 2.

**2. Role of Stack During `CALL` (Calling a Subroutine)**

* When the main program executes a ==yellow: `CALL` == instruction, the CPU must remember where to return after finishing the subroutine.
* **Near `CALL` (Intra-segment — within same Code Segment):**
1. Decrements `SP` by 2 (`SP ← SP - 2`).
2. Pushes the current ==yellow: 16-bit `IP` == (address of next instruction) onto the stack.
3. Loads `IP` with the starting offset of the subroutine.


* **Far `CALL` (Inter-segment — in a different Code Segment):**
1. Decrements `SP` by 2 and pushes ==yellow: 16-bit `CS` == onto the stack.
2. Decrements `SP` by 2 and pushes ==yellow: 16-bit `IP` == onto the stack.
3. Loads both `CS` and `IP` with the new subroutine segment and offset.



```text
  Before CALL: SP ──► [  Old Data  ]
  After Near CALL:    [  Old Data  ]
               SP ──► [ Saved IP   ]  (SP = SP - 2)

```

**3. Role of Stack During `RET` (Returning from a Subroutine)**

* At the end of the subroutine, the ==yellow: `RET` == instruction restores the saved return address from the stack:
* **Near `RET`:** Pops the top 2 bytes from stack into ==yellow: `IP` == and increments `SP` by 2 (`SP ← SP + 2`).
* **Far `RET`:** First pops 2 bytes into ==yellow: `IP` ==, then pops the next 2 bytes into ==yellow: `CS` == (`SP ← SP + 4`).

**4. Additional Role: Saving Registers & Nested Calls**

* Inside subroutines, `PUSH` and `POP` preserve register values (`AX, BX`, etc.) so main program data is not corrupted, and allow ==yellow: nested subroutines == (a subroutine calling another subroutine) in exact reverse order.

---

### Question 4: Write an 8086 program to check whether a number stored in memory is even or odd. [8 Marks]

**Logic Used**

* In binary, the ==yellow: Least Significant Bit (LSB / Bit 0) == of every **even** number is ==yellow: `0` ==, and every **odd** number is ==yellow: `1` ==.
* Shifting the number right by 1 bit (`ROR AL, 1` or `SHR AL, 1`) moves Bit 0 into the ==yellow: Carry Flag (`CF`) ==:
* If `CF = 0` $\rightarrow$ Number is **EVEN** (store `00H` in `RESULT`).
* If `CF = 1` $\rightarrow$ Number is **ODD** (store `01H` in `RESULT`).



**8086 Assembly Language Program**

```assembly
ASSUME CS:CODE, DS:DATA

DATA SEGMENT
    NUM    DB 25H       ; Input number stored in memory (25H = 37, Odd)
    RESULT DB ?         ; Output: 00H = Even, 01H = Odd
DATA ENDS

CODE SEGMENT
START:
    MOV AX, DATA        ; Initialize Data Segment
    MOV DS, AX

    MOV AL, NUM         ; Load the number from memory into AL
    ROR AL, 1           ; Rotate right by 1 bit (LSB moves into Carry Flag CF)
    JC  IS_ODD          ; Jump to IS_ODD if Carry Flag (CF) = 1

IS_EVEN:
    MOV RESULT, 00H     ; Store 00H in RESULT indicating Even number
    JMP EXIT            ; Jump to program end

IS_ODD:
    MOV RESULT, 01H     ; Store 01H in RESULT indicating Odd number

EXIT:
    MOV AH, 4CH         ; Terminate program and return to DOS
    INT 21H
CODE ENDS
END START

```

**Execution Trace**

* For `NUM = 25H` (`0010 0101` in binary): `ROR AL, 1` shifts LSB `1` into `CF` (`CF = 1`). `JC IS_ODD` triggers and stores ==yellow: `01H` == (Odd) in `RESULT`.
* For `NUM = 24H` (`0010 0100` in binary): `ROR AL, 1` shifts LSB `0` into `CF` (`CF = 0`). `JC` fails and stores ==yellow: `00H` == (Even) in `RESULT`.

---

## Unit IV: Interfacing and Peripheral Devices

### Question 1: Define DMA and explain its basic operation with a diagram. [8 Marks]

**1. Definition of DMA (Direct Memory Access)**

* ==yellow: DMA == is a high-speed data transfer technique that allows an external I/O peripheral to transfer bulk data ==yellow: directly to or from Main Memory (RAM) == without continuous intervention of the CPU.
* Managed by a dedicated hardware chip called the ==yellow: DMA Controller == (e.g., Intel ==yellow: 8237 / 8257 ==).

**2. Block Diagram of DMA Operation**

```text
  ┌───────────────────┐    1. HOLD     ┌─────────────────────────┐
  │       CPU         │◄───────────────│     DMA CONTROLLER      │
  │   (8085 / 8086)   │───────────────►│      (8237 / 8257)      │
  └─────────┬─────────┘    2. HLDA     └────▲───────────────┬────┘
            │ (Tri-stated)                  │ 0. DREQ       │ 3. DACK
            ▼                               │               ▼
  ══════════════════════════════════════════════════════════════════  System Bus
            ▲                                               ▲
            │ (4. Direct Bulk Data Transfer)                │
            ▼                                               ▼
  ┌───────────────────┐                           ┌───────────────────┐
  │    MAIN MEMORY    │                           │    I/O DEVICE     │
  │      (RAM)        │                           │  (Disk, ADC, etc) │
  └───────────────────┘                           └───────────────────┘

```

**3. Step-by-Step DMA Operation**

1. **DMA Request (`DREQ`):** When an I/O device wants to transfer data, it sends a ==yellow: `DREQ` == signal to the DMA Controller.
2. **Bus Request (`HOLD`):** The DMA Controller sends a ==yellow: `HOLD` == signal to the CPU requesting control of the system buses.
3. **Hold Acknowledge (`HLDA`):** CPU completes its current bus cycle, puts its Address, Data, and Control buses into ==yellow: high-impedance (tri-state) == mode, and sends ==yellow: `HLDA = 1` == to the DMA Controller.
4. **DMA Acknowledge (`DACK`) & Transfer:** The DMA Controller becomes the ==yellow: Bus Master ==, sends ==yellow: `DACK` == to the I/O device, generates memory addresses and `MEMR/MEMW` signals, and transfers data directly between I/O and RAM.
5. **Release of Buses:** Once the byte counter reaches zero, the DMA Controller drops `HOLD = 0`, and the CPU resumes normal program execution.

**4. Advantages**

* Eliminates CPU overhead (no instruction fetch/decode per byte), making bulk transfers (hard disks, sound/video cards) ==yellow: 10× to 100× faster ==.

---

### Question 2: Explain the architecture and operation of the 8255 Programmable Peripheral Interface (PPI), including its modes. [8 Marks]

**1. Introduction to Intel 8255 PPI**

* Intel ==yellow: 8255 == is a general-purpose ==yellow: Programmable Peripheral Interface (PPI) == chip used to connect parallel I/O devices to microprocessors (8085/8086).
* It provides ==yellow: 24 programmable I/O pins == grouped into three 8-bit ports: ==yellow: Port A (`PA0–PA7`) ==, ==yellow: Port B (`PB0–PB7`) ==, and ==yellow: Port C (`PC0–PC7`) == (split into `PC_Upper` and `PC_Lower`).

**2. Block Diagram of 8255 PPI**

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │                       8255 PPI ARCHITECTURE                         │
  │                                                                     │
  │  ┌──────────────┐    ┌───────────────────────────────────────────┐  │
  │  │ DATA BUS     │◄──►│        INTERNAL 8-BIT DATA BUS            │  │
  │  │ BUFFER (D0-7)│    └───▲──────────────▲──────────────▲─────────┘  │
  │  └──────────────┘        │              │              │            │
  │                          ▼              ▼              ▼            │
  │  ┌──────────────┐    ┌────────┐    ┌────────┐    ┌───────────────┐  │
  │  │ READ / WRITE │───►│ GROUP A│    │ GROUP B│    │ CONTROL WORD  │  │
  │  │ CONTROL LOGIC│    │ CONTROL│    │ CONTROL│    │   REGISTER    │  │
  │  │ (RD,WR,A0,A1,│    └───┬────┘    └───┬────┘    └───────────────┘  │
  │  │  CS, RESET)  │        │             │                            │
  │  └──────────────┘        ▼             ▼                            │
  │                    [Port A (8)]  [Port B (8)]                       │
  │                    [Port C_U(4)] [Port C_L(4)]                      │
  └─────────────────────────────────────────────────────────────────────┘

```

**3. Internal Blocks & Port Addressing**

* **Data Bus Buffer:** Bidirectional 8-bit buffer connecting 8255 to the CPU data bus (`D0–D7`).
* **Read/Write Control Logic:** Uses `CS`, `RD`, `WR`, `RESET`, and address pins ==yellow: `A1, A0` == to select internal registers:
* `A1 A0 = 00` $\rightarrow$ **Port A**
* `A1 A0 = 01` $\rightarrow$ **Port B**
* `A1 A0 = 10` $\rightarrow$ **Port C**
* `A1 A0 = 11` $\rightarrow$ **Control Word Register (CWR)**


* **Group A & Group B Control:** Group A controls **Port A + Port C Upper (`PC4–PC7`)**; Group B controls **Port B + Port C Lower (`PC0–PC3`)**.

**4. Operating Modes of 8255**

* **1. BSR Mode (Bit Set/Reset Mode — `D7 = 0` in CWR):**
* Applies ==yellow: only to Port C ==; allows setting (`1`) or resetting (`0`) any single pin of Port C (`PC0–PC7`) individually without affecting other pins.


* **2. I/O Modes (`D7 = 1` in CWR):**
* ==yellow: Mode 0 (Simple / Basic I/O) ==: Ports A, B, `PC_U`, and `PC_L` work as simple unlatched input or output ports without handshaking signals.
* ==yellow: Mode 1 (Strobed I/O with Handshaking) ==: Port A and Port B act as latched I/O ports while ==yellow: Port C pins act as handshaking signals == (`STB, IBF, INTR` for input; `OBF, ACK, INTR` for output).
* ==yellow: Mode 2 (Bidirectional Bus Mode) ==: ==yellow: Only Port A == works as a bidirectional 8-bit bus (both input and output) using `PC3–PC7` for handshaking; Port B operates in Mode 0 or Mode 1.



---

### Question 3: Explain the 8254 Programmable Interval Timer: control word, modes, and square-wave generation. [8 Marks]

**1. Introduction to Intel 8254 PIT**

* Intel ==yellow: 8254 == is a ==yellow: Programmable Interval Timer (PIT) == used to generate accurate time delays, event counts, and waveforms without burdening the CPU.
* Contains ==yellow: three independent 16-bit down counters == (**Counter 0, Counter 1, Counter 2**), each having `CLK` (clock input), `GATE` (enable input), and `OUT` (output pin).

**2. Control Word Format (8-Bit Register at `A1 A0 = 11`)**

```text
  ┌─────┬─────┬─────┬─────┬────┬────┬────┬─────┐
  │ D7  │ D6  │ D5  │ D4  │ D3 │ D2 │ D1 │ D0  │
  ├─────┴─────┼─────┴─────┼────┴────┴────┼─────┤
  │ SC1   SC0 │ RW1   RW0 │ M2   M1   M0 │ BCD │
  └───────────┴───────────┴──────────────┴─────┘

```

* **`SC1, SC0` (Select Counter):** `00` = Counter 0, `01` = Counter 1, `10` = Counter 2, `11` = Read-Back Command.
* **`RW1, RW0` (Read/Write Mode):** `00` = Counter Latch, `01` = LSB only, `10` = MSB only, `11` = LSB first then MSB.
* **`M2, M1, M0` (Operating Mode):** Selects Mode `0` to Mode `5` (`000` to `101`).
* **`BCD`:** `0` = 16-bit Binary counter (`0000H–FFFFH`); `1` = 4-decade BCD counter (`0000–9999`).

**3. Six Operating Modes of 8254**

* ==yellow: Mode 0 (Interrupt on Terminal Count) ==: `OUT` stays `0` while counting down and goes `1` when count reaches `0` (generates interrupt).
* ==yellow: Mode 1 (Hardware Retriggerable One-Shot) ==: Produces a single negative pulse of width equal to count $N$ triggered by a rising edge on `GATE`.
* ==yellow: Mode 2 (Rate Generator / Divide-by-N) ==: Generates periodic narrow negative pulses (1 clock wide) every $N$ clock cycles.
* ==yellow: Mode 3 (Square-Wave Generator) ==: Generates a continuous ==yellow: square wave == with 50% duty cycle (for even count $N$).
* ==yellow: Mode 4 (Software Triggered Strobe) ==: `OUT` stays `1` during countdown and outputs a single low pulse when count reaches `0`.
* ==yellow: Mode 5 (Hardware Triggered Strobe) ==: Similar to Mode 4, but countdown starts on a rising edge at `GATE`.

**4. Square-Wave Generation (Mode 3)**

* When programmed in ==yellow: Mode 3 (`M2 M1 M0 = 011`) == with `GATE = 1`:
* For an **even count $N$**: `OUT` remains ==yellow: HIGH for $N/2$ == clock cycles and ==yellow: LOW for $N/2$ == clock cycles, repeating automatically.
* For an **odd count $N$**: `OUT` remains HIGH for $(N+1)/2$ cycles and LOW for $(N-1)/2$ cycles.


* **Formula:** $\text{Count } (N) = \dfrac{f_{\text{CLK}}}{f_{\text{OUT}}}$. (e.g., for $f_{\text{CLK}} = 2\text{ MHz}$ and desired $f_{\text{OUT}} = 1\text{ kHz}$, $N = 2000$).

---

### Question 4: Differentiate between minimum-mode and maximum-mode configuration of 8086. [8 Marks]

**Introduction**

* Intel 8086 operates in two hardware configurations selected via ==yellow: Pin 33 (`MN/MX`) ==:
* ==yellow: `MN/MX = +5V (1)` == $\rightarrow$ **Minimum Mode** (Single-processor system).
* ==yellow: `MN/MX = 0V (0)` == $\rightarrow$ **Maximum Mode** (Multiprocessor system with 8087/8089).



**Comparison Table**

| S.No | Parameter | Minimum Mode (`MN/MX = 1`) | Maximum Mode (`MN/MX = 0`) |
| --- | --- | --- | --- |
| **1** | **Pin 33 (`MN/MX`)** | Connected to ==yellow: `+5V` (Logic 1) == | Connected to ==yellow: `GND` (Logic 0) == |
| **2** | **System Type** | ==yellow: Uniprocessor == (single 8086 CPU) | ==yellow: Multiprocessor == (8086 + 8087 / 8089) |
| **3** | **Control Signals** | Generated ==yellow: directly by 8086 == | Generated externally by ==yellow: 8288 Bus Controller == |
| **4** | **Status Signals** | `M/IO`, `RD`, `WR` available directly | `S0, S1, S2` status lines decoded by 8288 |
| **5** | **Bus Arbitration (DMA)** | Uses ==yellow: `HOLD` and `HLDA` == pins | Uses ==yellow: `RQ/GT0` and `RQ/GT1` == pins |
| **6** | **Instruction Queue Status** | Not available externally | Available via ==yellow: `QS0` and `QS1` == pins |
| **7** | **Hardware Cost & Design** | Simpler and cheaper (no 8288 needed) | More complex and costly (requires 8288) |
| **8** | **Bus Lock (`LOCK`)** | Not available | Available (`LOCK` pin prevents bus takeover) |

**Key Pin Reassignments (Pins 24–31)**

* In **Minimum Mode**, pins 24–31 act as: `INTA, ALE, DEN, DT/R, M/IO, WR, HLDA, HOLD`.
* In **Maximum Mode**, the same pins 24–31 change to: `QS1, QS0, S0, S1, S2, LOCK, RQ/GT1, RQ/GT0`.

---

### Question 5: Design a memory interface for EPROM and RAM chips, showing the address range and decoding. [8 Marks]

**Problem Statement (Standard Exam Design)**

* Interface ==yellow: 8 KB EPROM == (using two `4K × 8` chips) and ==yellow: 8 KB RAM == (using two `4K × 8` chips) with an 8085/8086 microprocessor using a ==yellow: `3-to-8 Decoder (74LS138)` ==, starting EPROM at `0000H` and RAM at `2000H`.

**1. Address Line Calculation**

* Each chip size is ==yellow: 4 KB == ($4096 = 2^{12}$ bytes), so ==yellow: 12 address lines (`A0 – A11`) == connect directly to all four memory chips.
* Remaining upper address lines (`A12, A13, A14, A15`) are used for ==yellow: Chip Select (`CS`) decoding == via `74LS138`.

**2. Address Decoding Table**

| Chip | `A15` | `A14` | `A13` | `A12` | `A11 – A0` | Starting Address | Ending Address | Decoder Output |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **EPROM-1 (4 KB)** | `0` | `0` | `0` | `0` | `000H – FFFH` | ==yellow: `0000H` == | ==yellow: `0FFFH` == | `Y0` (`000`) |
| **EPROM-2 (4 KB)** | `0` | `0` | `0` | `1` | `000H – FFFH` | ==yellow: `1000H` == | ==yellow: `1FFFH` == | `Y1` (`001`) |
| **RAM-1 (4 KB)** | `0` | `0` | `1` | `0` | `000H – FFFH` | ==yellow: `2000H` == | ==yellow: `2FFFH` == | `Y2` (`010`) |
| **RAM-2 (4 KB)** | `0` | `0` | `1` | `1` | `000H – FFFH` | ==yellow: `3000H` == | ==yellow: `3FFFH` == | `Y3` (`011`) |

**3. Interfacing Circuit Diagram**

```text
                    ┌───────────────────┐
  A12 ─────────────►│ A                 │
  A13 ─────────────►│ B     74LS138     ├──► Y0 ──► CS (EPROM-1: 0000H–0FFFH)
  A14 ─────────────►│ C   3-to-8 DECODER├──► Y1 ──► CS (EPROM-2: 1000H–1FFFH)
                    │                   ├──► Y2 ──► CS (RAM-1:   2000H–2FFFH)
  A15 ──────► (E1)  │                   ├──► Y3 ──► CS (RAM-2:   3000H–3FFFH)
  IO/M ─────► (E2)  └───────────────────┘
  +5V ──────► (E3)

  A0–A11 ─────────► Connected to Address Pins (A0–A11) of all 4 chips
  D0–D7  ◄────────► Connected to Data Pins (D0–D7) of all 4 chips
  RD     ─────────► Connected to OE (Output Enable) of EPROM-1, EPROM-2, RAM-1, RAM-2
  WR     ─────────► Connected to WE (Write Enable) of RAM-1 and RAM-2 only

```

**4. Key Interfacing Rules**

* **Enable Logic:** `74LS138` is enabled only when `A15 = 0` (`E1`), `IO/M = 0` (`E2`, Memory operation), and `E3 = +5V`.
* **Read/Write Connections:** ==yellow: `RD` == connects to `OE` of both EPROM and RAM chips, whereas ==yellow: `WR` == connects ==yellow: only to RAM chips == (since EPROM is read-only).

---

## Unit V: 80386 and Modern Processors

### Question 1: Explain and compare real mode and protected mode operation of the 80386. [8 Marks]

**Introduction**

* Intel 80386 operates in ==yellow: Real Mode ==, ==yellow: Protected Mode ==, and ==yellow: Virtual 8086 Mode ==.
* After reset, 80386 starts in ==yellow: Real Mode ==; setting ==yellow: `PE = 1` == (Bit 0 of `CR0`) switches it to ==yellow: Protected Mode ==.

**1. Real Mode Operation**

* **Fast 8086 Mode:** Operates like a high-speed 16-bit 8086 processor.
* **Memory & Segment Size:** Uses 20 address lines ($A_0–A_{19}$) to access ==yellow: 1 MB == memory, with a maximum segment size of ==yellow: 64 KB ==.
* **Address Calculation:** Segment registers store the base address directly:

$$\text{Physical Address} = (\text{Segment} \times 10\text{H}) + \text{Offset}$$


* **No Protection/Paging:** No privilege levels, no paging, and uses ==yellow: IVT == fixed at `00000H–003FFH`.

**2. Protected Mode Operation**

* **Full 32-Bit Power:** Uses 32 address lines ($A_0–A_{31}$) to access ==yellow: 4 GB physical memory == and ==yellow: 64 TB virtual memory == (max segment size = ==yellow: 4 GB ==).
* **Segment Selector & Descriptor Tables:** Segment registers hold a ==yellow: 16-bit Selector == (`13-bit Index + 1-bit TI + 2-bit RPL`) pointing to an ==yellow: 8-byte Descriptor == in ==yellow: GDT/LDT ==.
* **Address Translation:** $\text{Linear Address} = \text{Descriptor Base} + \text{32-bit Offset}$ (further translated to Physical Address if Paging `PG = 1`).
* **Security & Multitasking:** Supports ==yellow: 4 Privilege Rings (0–3) ==, hardware multitasking via ==yellow: TSS ==, paging, and ==yellow: IDT ==.

**3. Comparison Table**

| S.No | Basis | Real Mode | Protected Mode |
| --- | --- | --- | --- |
| **1** | **Activation** | Default on power-on/reset | Set ==yellow: `PE = 1` in `CR0` == |
| **2** | **Addressable Memory** | ==yellow: 1 MB == | ==yellow: 4 GB == physical, ==yellow: 64 TB == virtual |
| **3** | **Segment Register** | Holds segment base address | Holds ==yellow: 16-bit Selector == |
| **4** | **Max Segment Size** | ==yellow: 64 KB == | ==yellow: 4 GB == |
| **5** | **Protection** | Not supported | Supported (==yellow: Privilege Rings 0–3 ==) |
| **6** | **Paging & Multitasking** | Not supported | Supported (==yellow: 4 KB Paging & TSS ==) |
| **7** | **Interrupt Table** | ==yellow: IVT == (fixed at `00000H`) | ==yellow: IDT == (relocatable anywhere) |

---

### Question 2: Compare Intel Core i3, i5, i7, and Atom processors using suitable features. [8 Marks]

**Introduction**

* Intel manufactures processor families tailored to power efficiency and computing workloads: ==yellow: Intel Atom == targets ultra-low-power portable/IoT devices, whereas ==yellow: Core i3, i5, and i7 == target budget, mid-range, and high-end computers.

**Processor Overview**

* **Intel Atom:** Smallest, cheapest, ultra-low-power (`2–10 W`) CPU designed for maximum battery life in netbooks, tablets, and IoT/embedded devices.
* **Intel Core i3:** Budget entry-level processor with fewer cores and basic cache; ideal for office work, web browsing, and online classes.
* **Intel Core i5:** Mid-range all-rounder offering the best price-to-performance ratio with ==yellow: Turbo Boost == and larger cache; ideal for programming and gaming.
* **Intel Core i7:** High-end performance processor with maximum cores, ==yellow: Hyper-Threading ==, largest L3 cache, and highest clock speeds for 4K editing, 3D rendering, and AI workloads.

**Comparison Table**

| S.No | Feature | Intel Atom | Intel Core i3 | Intel Core i5 | Intel Core i7 |
| --- | --- | --- | --- | --- | --- |
| **1** | **Category** | ==yellow: Ultra-Low Power == | ==yellow: Entry-Level == | ==yellow: Mid-Range == | ==yellow: High-End == |
| **2** | **Cores** | 2 – 4 cores | 4 – 8 cores | 6 – 14 cores | 8 – 20 cores |
| **3** | **Clock Speed** | Low (`1.0–2.0 GHz`) | Moderate | High | ==yellow: Very High == |
| **4** | **Cache Memory** | Very Small (`1–4 MB`) | Small (`6–12 MB`) | Medium (`12–24 MB`) | ==yellow: Very Large (`18–36 MB`) == |
| **5** | **Turbo Boost** | Not supported | Limited / Basic | ==yellow: Supported == | ==yellow: Supported (Highest) == |
| **6** | **Power / Battery** | ==yellow: Very Low (Best battery) == | Low | Moderate | High power consumption |
| **7** | **Price** | Cheapest | Low | Medium | Expensive |
| **8** | **Best Applications** | IoT, netbooks, basic tasks | Study, office, browsing | Coding, gaming, multitasking | 4K editing, 3D, heavy rendering |

---

### Question 3: Explain the architecture of the 80386 microprocessor with a neat block diagram. [8 Marks]

**Introduction**

* Intel 80386 is a ==yellow: 32-bit microprocessor == with a ==yellow: 32-bit data bus == and ==yellow: 32-bit address bus ==, addressing ==yellow: 4 GB == physical memory and ==yellow: 64 TB == virtual memory using ==yellow: 6 parallel functional units ==.

**Block Diagram of 80386**

```text
  ┌─────────────────────────────────────────────────────────────────┐
  │                       BUS INTERFACE UNIT (BIU)                  │
  │               (32-bit Data Bus & 32-bit Address Bus)            │
  └──────────────┬──────────────────────────────────▲───────────────┘
                 │ (Code Bytes)                     │ (Physical Addr)
                 ▼                                  │
  ┌─────────────────────────────┐    ┌──────────────────────────────┐
  │    CODE PREFETCH UNIT       │    │     PAGING UNIT (PU)         │
  │   (16-Byte Prefetch Queue)  │    │  (Linear ──► Physical Addr)  │
  └──────────────┬──────────────┘    └──────────────▲───────────────┘
                 │                                  │ (Linear Addr)
                 ▼                                  │
  ┌─────────────────────────────┐    ┌──────────────────────────────┐
  │   INSTRUCTION DECODE UNIT   │    │   SEGMENTATION UNIT (SU)     │
  │   (3-Decoded Inst. Queue)   │    │ (Logical ──► Linear Addr)    │
  └──────────────┬──────────────┘    └──────────────▲───────────────┘
                 │                                  │
                 ▼                                  │
  ┌─────────────────────────────────────────────────┴───────────────┐
  │                       EXECUTION UNIT (EU)                       │
  │     [ Control Unit ]   [ 32-bit ALU ]   [ 32-bit Registers ]    │
  └─────────────────────────────────────────────────────────────────┘

```

**Six Functional Units**

* **1. Bus Interface Unit (BIU):** Connects 80386 to external memory/I/O via 32-bit address and data buses.
* **2. Code Prefetch Unit:** Fetches upcoming instruction bytes via BIU into a ==yellow: 16-byte prefetch queue ==.
* **3. Instruction Decode Unit:** Decodes instructions from the prefetch queue into micro-ops and stores up to ==yellow: 3 decoded instructions ==.
* **4. Execution Unit (EU):** Executes decoded instructions using the ==yellow: Control Unit ==, ==yellow: 32-bit ALU & Barrel Shifter ==, and ==yellow: 32-bit Register Bank == (`EAX–ESP, EFLAGS`).
* **5. Segmentation Unit (SU):** Translates ==yellow: Logical Address == into ==yellow: 32-bit Linear Address == and checks segment limits/privilege rings.
* **6. Paging Unit (PU):** Translates ==yellow: 32-bit Linear Address == into ==yellow: 32-bit Physical Address == using ==yellow: 4 KB pages == (when `PG = 1` in `CR0`).

---

### Question 4: Explain the paging mechanism in the 80386. [8 Marks]

**Introduction**

* ==yellow: Paging == converts a ==yellow: 32-bit Linear Address == into a ==yellow: 32-bit Physical Address == to support ==yellow: Virtual Memory == and eliminate external fragmentation.
* Enabled by setting ==yellow: `PG = 1` (Bit 31 of `CR0`) == in Protected Mode, dividing memory into ==yellow: 4 KB pages ==.

**32-Bit Linear Address Split & Two-Level Lookup**

```text
  [Linear Address] ──► [ DIR (10-bit) ]   [ TABLE (10-bit) ]   [ OFFSET (12-bit) ]
                            │                   │                     │
                            ▼                   ▼                     │
  [CR3 Register] ───► [Page Directory] ──► [Page Table] ───► [Page Frame Base]
                      (1,024 Entries)      (1,024 Entries)            │
                                                                      ▼
                                                         [32-bit Physical Address]

```

**Step-by-Step Translation**

* **1. `CR3` Register (PDBR):** Holds the base physical address of the ==yellow: Page Directory == (1,024 entries × 4 bytes = 4 KB).
* **2. Directory Lookup (`Bits 31–22`):** Upper 10 bits index into the Page Directory to fetch the base address of a ==yellow: Page Table ==.
* **3. Table Lookup (`Bits 21–12`):** Middle 10 bits index into the Page Table (1,024 entries) to fetch the base address of a ==yellow: 4 KB Physical Page Frame ==.
* **4. Byte Offset (`Bits 11–0`):** Lower 12 bits are added to the Page Frame base to form the final ==yellow: 32-bit Physical Address ==.
* **5. `TLB` (Translation Lookaside Buffer):** A 32-entry high-speed cache inside 80386 that stores recent page translations for fast access.

---

### Question 5: Write a short note on Pentium IV and compare 8086 and 80386. [8 Marks]

**Part A: Short Note on Pentium IV**

* **Launch & Architecture:** Launched by Intel in ==yellow: November 2000 == based on the ==yellow: NetBurst Microarchitecture == (`1.3 GHz – 3.8 GHz`).
* **Key Features:**
* ==yellow: Hyper-Pipelined Technology ==: Deep ==yellow: 20-stage pipeline == (later 31 stages) enabling high clock speeds.
* ==yellow: Rapid Execution Engine ==: Two integer ALUs running at ==yellow: double the core clock speed ==.
* ==yellow: Execution Trace Cache (L1) ==: Stores up to ==yellow: 12,000 decoded micro-ops == to avoid repeated decoding.
* ==yellow: Hyper-Threading (HT) ==: Makes 1 physical core appear as ==yellow: 2 logical CPUs == to the OS.
* ==yellow: Quad-Pumped FSB == (`400/533/800 MHz`) and ==yellow: SSE2/SSE3 == SIMD instructions for faster multimedia processing.



**Part B: Comparison Between 8086 and 80386**

| S.No | Parameter | 8086 Microprocessor | 80386 Microprocessor |
| --- | --- | --- | --- |
| **1** | **Processor Size** | ==yellow: 16-bit == | ==yellow: 32-bit == |
| **2** | **Data Bus** | 16-bit | 32-bit |
| **3** | **Address Bus** | 20-bit ($A_0 - A_{19}$) | 32-bit ($A_0 - A_{31}$) |
| **4** | **Physical Memory** | ==yellow: 1 MB == | ==yellow: 4 GB == |
| **5** | **Virtual Memory** | Not supported | ==yellow: 64 TB == |
| **6** | **Operating Modes** | Single mode (Real Mode) | 3 modes (==yellow: Real, Protected, Virtual 8086 ==) |
| **7** | **Prefetch Queue** | 6-byte queue | 16-byte queue |
| **8** | **Functional Units** | 2 units (`BIU` & `EU`) | ==yellow: 6 parallel units == |
| **9** | **Memory Protection & Paging** | Not supported | ==yellow: Supported == (Rings 0–3 & 4 KB Paging) |
| **10** | **Pin Count** | 40 pins (DIP) | 132 pins (PGA) |
---

## SHORT NOTES 
### [[Unit1 Microprocessor Notes.pdf]]
### [[Unit2 8086 Notes.pdf]]
### [[Unit3 ALP Interrupts Timing Notes.pdf]]
### [[Unit4 Memory IO Interfacing Notes.pdf]]
### [[Unit5 80386 Modern Processors Notes.pdf]]
