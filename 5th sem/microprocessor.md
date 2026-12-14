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

<img width="635" height="248" alt="image" src="https://github.com/user-attachments/assets/403e348f-65fd-4b2f-859c-58829fe34f85" />

---

### Question 3: Draw and explain the internal architecture/block diagram of the 8085 microprocessor. [8 Marks]

**Introduction**

* Intel 8085 is an ==yellow: 8-bit microprocessor == with an ==yellow: 8-bit data bus ==, ==yellow: 16-bit address bus ==, and ==yellow: 64 KB == memory capacity operating on ==yellow: +5V DC ==.

**Internal Block Diagram of 8085**

<img width="321" height="383" alt="image" src="https://github.com/user-attachments/assets/ffa261fb-9e54-49e2-a825-c7aaa9c25dd5" />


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

<img width="892" height="402" alt="image" src="https://github.com/user-attachments/assets/6a048847-7c92-45cd-ae56-76b74271c4f2" />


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

<img width="516" height="657" alt="image" src="https://github.com/user-attachments/assets/0cc72f4d-12bf-4148-a6b4-566d33cd669a" />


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
<img width="938" height="692" alt="image" src="https://github.com/user-attachments/assets/a9034727-ef62-4c21-ade8-171d9ac0816b" />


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

**1. What is an Interrupt in 8086?**

* **Definition:** An **interrupt** is a hardware signal or software instruction that temporarily pauses the execution of the main program so the microprocessor can execute a special subroutine called an **Interrupt Service Routine (ISR)** or Interrupt Handler.
* **Return to Main Program:** After executing the ISR, the processor automatically returns to the exact instruction in the main program where it was interrupted.
* **Total Interrupts:** Intel 8086 supports **256 vectored interrupts**, numbered from **`INT 00H` to `INT FFH**` (`Type 0` to `Type 255`).

---

**2. Classification / Types of 8086 Interrupts**

**A. Hardware Interrupts (External Interrupts)**
Triggered by external peripheral devices via two dedicated hardware pins:

* **`NMI` (Non-Maskable Interrupt – Pin 17):**
* Edge-triggered (low-to-high transition), **cannot be disabled** by software (`CLI` has no effect).
* Highest-priority external interrupt, fixed internally as a **Type 2** interrupt (used for critical emergencies like power failure or memory parity errors).


* **`INTR` (Maskable Interrupt Request – Pin 18):**
* Level-triggered, general-purpose interrupt that **can be enabled or disabled** using the **Interrupt Flag (`IF`)** via `STI` (`IF = 1`) and `CLI` (`IF = 0`).
* When `INTR` occurs, the CPU sends **`INTA`** (Interrupt Acknowledge) twice to read the 8-bit interrupt type number (`00H–FFH`) from an external controller (like Intel 8259 PIC).



**B. Software Interrupts (Internal / Instruction-Triggered)**

* Triggered directly by executing the **`INT n`** instruction inside a program (where `n` is any type from `00H` to `FFH`), such as `INT 21H` (DOS system calls) or `INT 10H` (BIOS video services).
* Software interrupts are non-maskable and execute faster because no external `INTA` bus cycles are needed.

**C. Dedicated / Predefined Interrupts (`Type 0` to `Type 4`)**
Intel reserves the first **5 interrupt types (`Type 0 – Type 4`)** for specific internal CPU conditions and hardware pins, while **`Type 5 – Type 31`** are reserved by Intel for future processors, and **`Type 32 – Type 255`** are user-defined:

| Interrupt Type | Name / Trigger Source | Description |
| --- | --- | --- |
| **Type 0 (`INT 0`)** | **Divide Error** | Triggered automatically when division by zero occurs or quotient overflows `AL`/`AX`. |
| **Type 1 (`INT 1`)** | **Single Step** | Triggered after every instruction when Trap Flag **`TF = 1`** (used for program debugging). |
| **Type 2 (`INT 2`)** | **`NMI` Pin** | Non-maskable hardware interrupt for emergency events. |
| **Type 3 (`INT 3`)** | **Breakpoint** | 1-byte instruction (`CCH`) inserted by debuggers to halt execution at a specific point. |
| **Type 4 (`INT 4`)** | **Overflow (`INTO`)** | Triggered by `INTO` instruction if the Overflow Flag **`OF = 1`** after signed arithmetic. |

---

**3. Interrupt Vector Table (IVT)**

* **Location & Size:** Stored in the first **1 KB** of physical memory from **`00000H` to `003FFH**`.
* **Structure:** Holds **256 interrupt vectors** (`Type 0` to `Type 255`). Each vector occupies **4 bytes**:
* **Lower 2 bytes:** Starting **16-bit Offset (`IP`)** of the ISR.
* **Upper 2 bytes:** Starting **16-bit Code Segment (`CS`)** base address of the ISR.


* **Vector Address Formula:**

$$\text{IVT Starting Address} = \text{Interrupt Type } (n) \times 4$$



*(Example: For `INT 21H` ($33_{10}$), IVT address = $33 \times 4 = 132_{10} =$ **`00084H` to `00087H**`).*

```text
  Memory Address        IVT Entry (4 Bytes per Interrupt Type)
  00000H – 00003H  ──►  Type 0 (Divide Error)   [ IP Low | IP High | CS Low | CS High ]
  00004H – 00007H  ──►  Type 1 (Single Step)    [ IP Low | IP High | CS Low | CS High ]
  00008H – 0000BH  ──►  Type 2 (NMI)            [ IP Low | IP High | CS Low | CS High ]
  0000CH – 0000FH  ──►  Type 3 (Breakpoint)     [ IP Low | IP High | CS Low | CS High ]
  00010H – 00013H  ──►  Type 4 (Overflow)       [ IP Low | IP High | CS Low | CS High ]
        ...                        ...
  003FCH – 003FFH  ──►  Type 255 (User Defined) [ IP Low | IP High | CS Low | CS High ]

```

---

**4. Step-by-Step Interrupt Execution Procedure**
Whenever an interrupt of type $n$ occurs, the 8086 performs the following sequence automatically:

1. **Complete Current Instruction:** The CPU finishes executing the ongoing instruction.
2. **Save Flag Register:** Decrements `SP` by 2 (`SP ← SP - 2`) and pushes the **16-bit Flag Register** onto the Stack.
3. **Clear `IF` and `TF`:** Resets the Interrupt Flag (**`IF = 0`**) to disable further maskable `INTR` interrupts and resets the Trap Flag (**`TF = 0`**) to disable single-stepping inside the ISR.
4. **Save Return Address (`CS` & `IP`):**
* Decrements `SP` by 2 and pushes the current **`CS`** onto the Stack.
* Decrements `SP` by 2 and pushes the current **`IP`** (address of the next instruction) onto the Stack.


5. **Fetch ISR Address from IVT:** Multiplies interrupt type $n \times 4$ to locate the 4-byte entry in the IVT, loading the first 2 bytes into **`IP`** and the next 2 bytes into **`CS`**.
6. **Execute ISR & Return (`IRET`):** The CPU executes the ISR at `[CS:IP]`. At the end of the ISR, the **`IRET`** (Interrupt Return) instruction pops `IP`, `CS`, and the `Flag Register` back from the Stack (`SP ← SP + 6`), resuming the main program seamlessly.

The 8086 interrupt system uses 256 vectored interrupts mapped through a 1 KB Interrupt Vector Table (`00000H–003FFH`) and relies on the Stack to save and restore processor state (`Flags, CS, IP`) during ISR execution.

---

### Question 2: Draw and explain the 8086 minimum-mode timing diagram for a read or write cycle. [8 Marks]

**Introduction**

* In ==yellow: Minimum Mode == (`MN/MX = 1`), the 8086 directly generates all bus control signals (`ALE, RD, WR, M/IO, DT/R, DEN`).
* One bus cycle takes ==yellow: 4 clock cycles (`T1, T2, T3, T4`) ==, plus wait states (`Tw`) if `READY = 0`.

**Timing Diagram: 8086 Minimum-Mode Memory Read Cycle**

<img width="915" height="578" alt="image" src="https://github.com/user-attachments/assets/f916deaf-02c2-4983-83ab-fa46d7992ad7" />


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

**Q. Define DMA and explain its basic operation with a diagram. [8 Marks]**

**1. Definition of DMA (Direct Memory Access)**

* **DMA (Direct Memory Access)** is a high-speed data transfer technique that allows an external I/O peripheral (like a hard disk, sound card, or ADC) to transfer bulk data **directly to or from Main Memory (RAM)** without continuous intervention from the CPU.
* **Why Needed:** In normal programmed I/O, every byte passes through the CPU (`I/O -> CPU -> RAM`), which wastes CPU clock cycles. DMA bypasses the CPU during data transfer, making bulk transfers **10x to 100x faster**.
* **DMA Controller:** This process is managed by a dedicated hardware chip called the **DMA Controller** (e.g., Intel **8237** or **8257**), which temporarily takes control of the system buses.

---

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

---

**3. Basic Operation of DMA (Step-by-Step)**

1. **DMA Request (`DREQ`):** When an I/O device is ready to send or receive bulk data, it sends a **DMA Request (`DREQ`)** signal to the DMA Controller.
2. **Bus Request (`HOLD`):** The DMA Controller sends a **`HOLD`** signal to the CPU, requesting control over the Address, Data, and Control buses.
3. **Hold Acknowledge (`HLDA`):**
* The CPU finishes its current bus cycle.
* The CPU puts its Address, Data, and Control buses into a **high-impedance (tri-state)** disconnected state.
* The CPU sends **`HLDA = 1`** (Hold Acknowledge) to the DMA Controller, handing over bus ownership.


4. **DMA Acknowledge (`DACK`) & Data Transfer:**
* The DMA Controller becomes the **Bus Master** and sends **`DACK`** to the I/O device.
* It places the target memory address on the Address Bus and activates **`MEMR` / `MEMW**` and **`IOR` / `IOW**` control signals so data moves **directly between the I/O device and RAM**.


5. **Termination & Bus Release:**
* After each byte/word transfer, the DMA Controller increments its **Address Register** and decrements its **Byte Counter**.
* When the counter reaches zero (transfer complete), the DMA Controller drops **`HOLD = 0`**, the CPU drops **`HLDA = 0`**, and the CPU resumes normal program execution.



---

**4. DMA Data Transfer Modes**

* **Burst Mode:** DMA Controller transfers the **entire block of data** in one continuous stretch before returning the bus to the CPU (fastest, but pauses the CPU during transfer).
* **Cycle Stealing Mode:** DMA Controller transfers **one byte per bus cycle** and immediately returns the bus to the CPU (slower transfer, but CPU continues running smoothly).
* **Transparent (Hidden) Mode:** DMA transfers data **only when the CPU is busy executing internal instructions** and not using the system bus (zero slowdown for CPU).

---

**5. Advantages of DMA**

* **High Speed:** Eliminates instruction fetch/decode overhead for every byte transferred.
* **Frees the CPU:** Allows the processor to perform calculations while large data blocks move in the background.


---

### Question 2: Explain the architecture and operation of the 8255 Programmable Peripheral Interface (PPI), including its modes. [8 Marks]

<img width="1006" height="723" alt="image" src="https://github.com/user-attachments/assets/f75eddf2-34b2-4252-a1ee-79e55e4c5ef3" />


---

### Diagram ke Hisab se 8255 PPI ka Easy Explanation

**1. Supply (+5V & GND) [Top-Left]**

* 8255 chip ko chalane ke liye **+5V** power supply aur **GND** (Ground) diya jaata hai.



**2. Data Bus Buffer (`D7 – D0`) [Middle-Left]**

* Ye ek **two-way (bidirectional) darwaza** hai jo bahar ke CPU data bus (`D7–D0`) ko andar ke **8-bit Internal Bus** se jodta hai.


* CPU jo bhi data ya command bhejta/padhta hai, woh isi buffer se hokar guzarta hai.



**3. Read/Write Control Logic [Bottom-Left]**

* Ye poori chip ka **manager** hai jo CPU ke 6 signals leta hai:


* **`RD` (Read):** `0` hone par CPU data padhta hai.


* **`WR` (Write):** `0` hone par CPU data ya control word likhta hai.


* **`A0, A1`:** Batate hain ki kaunsa port select hua hai (`00` = Port A, `01` = Port B, `10` = Port C, `11` = Control Register).


* **`RESET`:** `1` hone par sab kuch reset ho jaata hai aur saare ports Input ban jaate hain.


* **`CS` (Chip Select):** `0` hone par hi 8255 chip ON hoti hai.




* *Arrow dekho:* Yahan se brown/orange lines nikal kar **Data Bus Buffer**, **Group A Control**, **Group B Control**, aur chaaron **Ports** ko command/enable signal bhejti hain.



**4. 8-bit Internal Bus [Center Vertical Strip]**

* Ye beech ki **main highway** hai jo Data Bus Buffer, Group Controls, aur chaaron I/O Ports ko aapas mein jodti hai.



**5. Group A Control & Group A Ports [Top-Middle & Top-Right]**

* **Group A Control** CPU se command lekar do ports ko control karta hai (pink arrows dekho):


1. **Group A Port A (8-bit):** `PA7 – PA0` pins (Input, Output, ya Bidirectional ban sakta hai).


2. **Group A Port C Upper (4-bit):** `PC7 – PC4` (`PC_U`) pins.





**6. Group B Control & Group B Ports [Bottom-Middle & Bottom-Right]**

* **Group B Control** neeche ke do ports ko control karta hai (pink arrows dekho):


1. **Group B Port C Lower (4-bit):** `PC3 – PC0` (`PC_L`) pins.


2. **Group B Port B (8-bit):** `PB7 – PB0` pins (Input ya Output ban sakta hai).





---

### Diagram Yaad Rakhne ki Super Easy Trick (Left $\rightarrow$ Center $\rightarrow$ Right)

1. **Left side (3 cheezein):** Upar **Supply (+5V/GND)**, beech mein **Data Bus Buffer (`D7–D0`)**, neeche **Read/Write Control Logic (`RD, WR, A0, A1, RESET, CS`)**.


2. **Center (Vertical):** **8-bit Internal Bus**.


3. **Middle-Right (2 Controls):** Upar **Group A Control**, neeche **Group B Control**.


4. **Right Side (4 Ports):** Upar se neeche order yaad rakh—**Port A (8)** $\rightarrow$ **Port C Upper (4)** $\rightarrow$ **Port C Lower (4)** $\rightarrow$ **Port B (8)**.



*(Aur exam mein iske baad wahi 4 modes—**BSR Mode, Mode 0, Mode 1, Mode 2**—likh dena, 8 mein se 8 pakke!)*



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

**Minimum Mode vs. Maximum Mode of 8086 (Super Short & Exam-Ready)**

* **Mode Selection:** Decided by **Pin 33 (`MN/MX`)**:
* **`MN/MX = 1` (+5V):** Minimum Mode (Single processor)
* **`MN/MX = 0` (GND):** Maximum Mode (Multiprocessor)



| S.No | Basis | Minimum Mode (`MN/MX = 1`) | Maximum Mode (`MN/MX = 0`) |
| --- | --- | --- | --- |
| **1** | **Pin 33 (`MN/MX`)** | Connected to **+5V (Logic 1)** | Connected to **GND (Logic 0)** |
| **2** | **Processor Count** | **Single** 8086 processor | **Multiple** processors (8086 + 8087/8089) |
| **3** | **Control Signals** | Generated **directly by 8086** (`M/IO, RD, WR`) | Generated externally by **8288 Bus Controller** |
| **4** | **DMA Signals** | Uses **`HOLD` & `HLDA**` | Uses **`RQ/GT0` & `RQ/GT1**` |
| **5** | **Status & Queue Pins** | Not available | `S0, S1, S2` & `QS0, QS1` available |
| **6** | **Bus Lock (`LOCK`)** | Not supported | Supported (`LOCK` pin active) |
| **7** | **Cost & Circuit** | Simple & low cost | Complex & expensive (needs 8288 chip) |

**Quick Memory Trick:**

* **Min Mode (`1`)** = **1** CPU, **direct** control signals, `HOLD/HLDA`, cheap.
* **Max Mode (`0`)** = **Many** CPUs, **8288** controller needed, `RQ/GT`, `LOCK` pin.






---

## Unit V: 80386 and Modern Processors

### Question 1: Explain and compare real mode and protected mode operation of the 80386. [8 Marks]


**Introduction**

* **Operating Modes:** 80386 works in three modes: **Real Mode**, **Protected Mode**, and **Virtual 8086 Mode**.
* **Default Start:** After power-on or reset, 80386 starts in **Real Mode**.
* **Mode Switch:** Setting the **PE (Protection Enable)** bit (Bit 0) of register **CR0** to `1` switches it to **Protected Mode**.

---

**(A) Real Mode Operation**

* **High-Speed 8086:** It behaves like a very fast 16-bit 8086 processor.
* **Memory Limit:** Uses 20 address lines ($A_0 - A_{19}$) to access a maximum of **1 MB** physical memory.
* **Segment Size:** Maximum size of one segment is **64 KB**.
* **Segment Registers:** Store the **actual segment base address** directly (no selector).
* **Address Formula:** $\text{Physical Address} = (\text{Segment} \times 10\text{H}) + \text{Offset}$.
* **No Security:** No protection, no paging, and no multitasking. All programs run with full access (Privilege Level 0).
* **Interrupts:** Uses **Interrupt Vector Table (IVT)** fixed at memory location `00000H – 003FFH`.
* **Main Use:** System initialization (setting up GDT/IDT) and running old DOS/8086 programs.

```text
  Segment (16-bit) ──► [ × 10H ] ──┐
                                   ├──► ( + ) ──► 20-bit Physical Address (1 MB max)
  Offset (16-bit)  ────────────────┘

```

---

**(B) Protected Mode Operation**

* **How to Enter:** Create GDT & IDT $\rightarrow$ Load via `LGDT`/`LIDT` $\rightarrow$ Set `PE = 1` in `CR0` $\rightarrow$ Far `JMP` to reload `CS`.
* **Segment Selector:** Segment registers store a **16-bit Selector** made of:
* **Index (13 bits):** Selects descriptor number (`0 – 8191`).
* **TI (1 bit):** Table Indicator (`0 = GDT`, `1 = LDT`).
* **RPL (2 bits):** Requested Privilege Level (`0 – 3`).


* **Descriptor Table:** The selector points to an **8-byte Descriptor** in GDT or LDT containing Base Address, Limit, and Access Rights.
* **Address Formula:**
* $\text{Linear Address} = \text{Descriptor Base} + 32\text{-bit Offset}$.
* If Paging is ON (`PG = 1`), the Paging Unit converts Linear Address into **Physical Address**.


* **Memory Limit:** Uses 32 address lines ($A_0 - A_{31}$) to access **4 GB** physical memory and **64 TB** virtual memory. Max segment size is **4 GB**.
* **Protection:** Supports **4 Privilege Levels (Ring 0 to Ring 3)**, limit check, and type check. Violations trigger an exception.
* **Multitasking & Paging:** Supports hardware multitasking via **TSS (Task State Segment)**, virtual memory via **Paging**, and **Virtual 8086 mode**.
* **Interrupts:** Uses **Interrupt Descriptor Table (IDT)** with 8-byte gate descriptors (placed anywhere in memory).

```text
  Selector ────► [GDT / LDT] ────► Base (32-bit) ──┐
                                                   ├──► ( + ) ──► Linear Addr ──► (Paging PG=1) ──► Physical Addr (4 GB)
  Offset (32-bit) ─────────────────────────────────┘

```

---

**(C) Comparison: Real Mode vs. Protected Mode**

| S.No | Basis | Real Mode | Protected Mode |
| --- | --- | --- | --- |
| **1** | **Entry** | Default after reset | Set **PE = 1** in **CR0** |
| **2** | **Addressable Memory** | 1 MB | 4 GB physical, 64 TB virtual |
| **3** | **Address Lines Used** | 20 ($A_0 - A_{19}$) | 32 ($A_0 - A_{31}$) |
| **4** | **Segment Register** | Holds segment base address | Holds **16-bit Selector** (Index + TI + RPL) |
| **5** | **Address Calculation** | $(\text{Segment} \times 10\text{H}) + \text{Offset}$ | $\text{Descriptor Base} + \text{Offset}$ ($\rightarrow$ Paging) |
| **6** | **Max Segment Size** | 64 KB | 4 GB |
| **7** | **Offset Size** | 16-bit | 32-bit |
| **8** | **Protection** | No | Yes (PL 0–3, limit/type check) |
| **9** | **Paging / Virtual Memory** | No | Yes |
| **10** | **Multitasking** | No | Yes (TSS, hardware task switching) |
| **11** | **Interrupt Table** | IVT (4-byte vectors at `00000H`) | IDT (8-byte gate descriptors, anywhere) |
| **12** | **Descriptor Tables** | Not used | GDT, LDT, IDT used |
| **13** | **Use** | System initialization, DOS programs | Modern OS (Windows, Linux) |

Real Mode makes 80386 act like a fast 8086 for booting and setup, whereas Protected Mode provides 4 GB memory, segmentation, paging, protection, and multitasking for modern operating systems.


---

### Question 2: Compare Intel Core i3, i5, i7, and Atom processors using suitable features. [8 Marks]



**Introduction**

* Intel manufactures different processor families tailored to specific performance, power consumption, and cost requirements.
* **Intel Atom** is built for ultra-low-power, battery-saving devices, while **Core i3, i5, and i7** are designed for desktops and laptops ranging from basic daily tasks to heavy professional workloads.

---

**1. Processor Overview (Point-Wise)**

* **Intel Atom (Ultra-Low-Power Processor)**
* **Overview:** Smallest, cheapest, and lowest power-consuming processor family (`2 W – 10 W` TDP).
* **Performance:** Features fewer, simpler cores (2–4 cores) with lower clock speeds and small cache.
* **Applications:** Used in small tablets, mini laptops (netbooks), smart kiosks, and IoT/embedded devices where long battery life is the top priority.


* **Intel Core i3 (Entry-Level Processor)**
* **Overview:** Budget-friendly starting processor of the Core series meant for everyday computing.
* **Performance:** Features 4–8 cores with moderate clock speed, Hyper-Threading, and a small cache memory.
* **Applications:** Ideal for online classes, web browsing, MS Office (Word/Excel), watching videos, and basic coding (not suited for heavy gaming or 4K video editing).


* **Intel Core i5 (Mid-Range All-Rounder Processor)**
* **Overview:** Most popular mainstream processor offering the best balance between price and performance.
* **Performance:** Features more cores (6–14 cores), larger cache memory, and **Turbo Boost** (automatic clock speed boost under heavy load).
* **Applications:** Best for college engineering projects, programming (VS Code, Android Studio), gaming, multitasking, and medium video editing.


* **Intel Core i7 (High-End Performance Processor)**
* **Overview:** Flagship consumer processor built for maximum speed and heavy computing workloads.
* **Performance:** Features high core counts (8–20 cores), very large L3 cache memory, Hyper-Threading, and the highest Turbo Boost clock speeds.
* **Applications:** Built for 4K video editing, high-graphics gaming, 3D rendering/animation, and machine learning (consumes more power and is expensive).



---

**2. Comparison Table**

| S.No | Feature | Intel Atom | Intel Core i3 | Intel Core i5 | Intel Core i7 |
| --- | --- | --- | --- | --- | --- |
| **1** | **Category** | Ultra-Low Power | Entry-Level | Mid-Range | High-End |
| **2** | **Core Count** | 2 – 4 cores | 4 – 8 cores | 6 – 14 cores | 8 – 20 cores |
| **3** | **Clock Speed** | Low (`1.0 – 2.0 GHz`) | Moderate | High | Very High |
| **4** | **Cache Memory** | Very Small (`1 – 4 MB`) | Small (`6 – 12 MB`) | Medium (`12 – 24 MB`) | Very Large (`18 – 36 MB`) |
| **5** | **Turbo Boost** | Not supported | Limited / Basic | Supported (Good) | Supported (Highest) |
| **6** | **Hyper-Threading** | Limited | Supported | Supported | Supported |
| **7** | **Power / Battery Use** | Very Low (Best battery) | Low | Moderate | High |
| **8** | **Price** | Cheapest | Budget / Low | Medium | Expensive |
| **9** | **Best Applications** | IoT, netbooks, basic browsing | Study, office work, movies | Coding, gaming, multitasking | 4K editing, heavy gaming, 3D |

---

**Conclusion**

* **Intel Atom** excels in power efficiency and portable embedded systems, **Core i3** handles everyday study and office tasks, **Core i5** delivers the best price-to-performance balance for programming and gaming, and **Core i7** powers the most demanding computing applications.


---

### Question 3: Explain the architecture of the 80386 microprocessor with a neat block diagram. [8 Marks]


**Introduction**

* **32-Bit Microprocessor:** Intel **80386** is a 32-bit microprocessor featuring a **32-bit data bus** and a **32-bit address bus**.
* **Memory Capacity:** It can address up to **4 GB** ($2^{32}$ bytes) of physical memory and **64 TB** ($2^{46}$ bytes) of virtual memory.
* **Parallel Processing:** Its internal architecture is divided into **6 functional units** operating in parallel (pipelining) to achieve high-speed instruction execution.

---

**Block Diagram of Intel 80386 Architecture**

<img width="1168" height="601" alt="image" src="https://github.com/user-attachments/assets/ed62f433-8ab4-4a9e-8560-7fd34b39bba8" />

---

**Functional Units of 80386 (Point-Wise)**

**1. Bus Interface Unit (BIU)**

* Acts as the bridge between the 80386 microprocessor and external memory or I/O devices.
* Controls the **32-bit Data Bus** and **32-bit Address Bus** to fetch instructions and read/write data.
* Manages bus control signals and prioritizes bus requests from other internal units.

**2. Code Prefetch Unit**

* Fetches upcoming machine instructions from memory via the BIU whenever the external bus is idle.
* Stores these raw instruction bytes in a **16-byte Prefetch Queue** (FIFO), reducing CPU wait time during instruction fetch.

**3. Instruction Decode Unit**

* Reads raw instruction bytes from the 16-byte prefetch queue and decodes them into internal micro-instructions.
* Stores up to **3 decoded instructions** in a dedicated **Decoded Instruction Queue** so the Execution Unit can execute them immediately.

**4. Execution Unit (EU)**

* Executes the decoded instructions received from the Instruction Decode Unit.
* Consists of three key subunits:
* **Control Unit:** Generates internal timing and control signals to coordinate execution.
* **32-Bit ALU & Barrel Shifter:** Performs fast 32-bit arithmetic, logical, and multi-bit shift/rotate operations in a single clock cycle.
* **Register Bank:** Contains eight 32-bit general-purpose registers (`EAX, EBX, ECX, EDX, ESI, EDI, EBP, ESP`), instruction pointer (`EIP`), and `EFLAGS`.



**5. Segmentation Unit (SU)**

* Translates a **Logical Address** (16-bit Selector + 32-bit Offset) into a **32-bit Linear Address** using descriptor tables (**GDT / LDT**).
* Enforces hardware memory protection by checking segment limits, access rights, and **4 Privilege Rings (Ring 0 to Ring 3)**.

**6. Paging Unit (PU)**

* Translates the **32-bit Linear Address** (from the Segmentation Unit) into a **32-bit Physical Address**.
* Divides memory into **4 KB pages** using a two-level lookup (Page Directory and Page Table) along with a **32-entry TLB cache** to support **Virtual Memory** and multitasking (enabled via the `PG` bit in `CR0`).

---

**Conclusion**

* By combining a 6-stage parallel pipeline with dedicated on-chip Segmentation and Paging units, the Intel 80386 delivers fast 32-bit processing, hardware memory protection, and virtual memory support for modern operating systems.

---

### Question 4: Explain the paging mechanism in the 80386. [8 Marks]

**Introduction**

* **What is Paging:** Paging is a hardware memory-management mechanism in the Intel 80386 that translates a **32-bit Linear Address** (generated by the Segmentation Unit) into a **32-bit Physical Address**.
* **Purpose:** It enables **Virtual Memory** (allowing programs larger than physical RAM to run using disk swap space) and eliminates **external memory fragmentation**.
* **Activation:** Paging works only in **Protected Mode** and is enabled by setting the **PG (Paging) bit (Bit 31)** of Control Register **CR0** to `1`.

---

**Key Components of 80386 Paging**

* **Page Size:** Both linear memory and physical RAM are divided into fixed-size blocks of **4 KB** ($2^{12} = 4,096$ bytes).
* **CR3 Register (Page Directory Base Register – PDBR):** Stores the starting physical base address of the **Page Directory**.
* **Two-Level Table Hierarchy:**
1. **Page Directory:** A 4 KB table containing **1,024 Page Directory Entries (PDEs)** (4 bytes each). Each entry points to a Page Table.
2. **Page Table:** A 4 KB table containing **1,024 Page Table Entries (PTEs)** (4 bytes each). Each entry points to a **4 KB Physical Page Frame** in RAM.


* **TLB (Translation Lookaside Buffer):** A high-speed **32-entry on-chip cache** that stores the most recently used linear-to-physical page translations to avoid slow two-level RAM lookups.

---

**32-Bit Linear Address Format**
The 32-bit Linear Address is split into **three fields**:

```text
  ┌─────────────────────┬─────────────────────┬─────────────────────┐
  │  DIRECTORY (10-bit) │    TABLE (10-bit)   │   OFFSET (12-bit)   │
  │    Bits (31 – 22)   │    Bits (21 – 12)   │    Bits (11 – 0)    │
  └─────────────────────┴─────────────────────┴─────────────────────┘

```

* **Directory (`Bits 31–22` – 10 bits):** Selects 1 out of 1,024 entries in the **Page Directory**.
* **Table (`Bits 21–12` – 10 bits):** Selects 1 out of 1,024 entries in the **Page Table**.
* **Offset (`Bits 11–0` – 12 bits):** Selects the exact byte inside the **4 KB Physical Page Frame** ($2^{12} = 4,096$ bytes).

---

**Block Diagram of 80386 Paging Mechanism**

```text
  [32-bit Linear Address] ──► [ DIR (10) ]      [ TABLE (10) ]      [ OFFSET (12) ]
                                   │                  │                    │
                                   ▼                  ▼                    │
  [CR3 (PDBR)] ──────────► [Page Directory] ─► [Page Table] ────► [Page Frame Base]
                           (1,024 Entries)     (1,024 Entries)             │
                                                                           ▼
                                                             [32-bit Physical Address]

```

---

**Step-by-Step Address Translation Process**

1. **TLB Check:** The Paging Unit first checks if the page translation is already cached in the **TLB**. If found (**TLB Hit**), the physical address is generated immediately.
2. **Page Directory Lookup:** On a TLB Miss, **CR3** provides the base address of the **Page Directory**. The upper **10-bit Directory** field is added to locate the **Page Directory Entry (PDE)**, which gives the base address of the **Page Table**.
3. **Page Table Lookup:** The middle **10-bit Table** field is added to the Page Table base to locate the **Page Table Entry (PTE)**, which gives the base address of the **4 KB Physical Page Frame**.
4. **Physical Address Formation:** The lower **12-bit Offset** is added to the Page Frame base address to produce the final **32-bit Physical Address**.

---

**Page Table Entry (PTE) Control Bits (Important for Exams)**
Each 32-bit entry contains the 20-bit Page Frame Address along with status/protection bits:

* **`P` (Present Bit):** `1` = Page is currently in physical RAM; `0` = Page is on hard disk (triggers a **Page Fault** exception so the OS can load it).
* **`R/W` (Read/Write Bit):** `0` = Read-only page; `1` = Read/Write allowed.
* **`U/S` (User/Supervisor Bit):** `0` = Supervisor/OS level only (Rings 0–2); `1` = Accessible by User programs (Ring 3).
* **`A` (Accessed) & `D` (Dirty):** `A = 1` indicates the page was read/written; `D = 1` indicates the page was modified (must be saved to disk before swapping out).

---

**Advantages of Paging**

* **Virtual Memory Support:** Allows execution of programs larger than available physical RAM by swapping inactive 4 KB pages to disk.
* **No External Fragmentation:** Any free 4 KB physical page frame can be mapped to any linear page without needing contiguous memory.
* **Page-Level Protection:** Protects OS code and user data using `R/W` and `U/S` permission bits.

The 80386 paging mechanism uses a two-level table structure (Page Directory and Page Table) accelerated by the TLB cache to translate linear addresses into physical addresses, enabling virtual memory and secure multitasking.

---

### Question 5: Write a short note on Pentium IV and compare 8086 and 80386. [8 Marks]

**Part A: Short Note on Intel Pentium IV**

**Introduction**

* **Launch:** Intel launched the **Pentium IV** in **November 2000** as a 7th-generation x86 processor.
* **Microarchitecture:** Built on the new **NetBurst Microarchitecture** (32-bit x86, later extended to 64-bit EM64T).
* **Primary Goal:** Engineered specifically to achieve ultra-high clock speeds ranging from **1.3 GHz up to 3.8 GHz**.

**Key Features of Pentium IV**

* **Hyper-Pipelined Technology:** Features a deep **20-stage pipeline** (expanded to 31 stages in Prescott models) compared to 10 stages in Pentium III, enabling higher clock frequencies.
* **Rapid Execution Engine:** Two integer ALUs run at **twice the core clock frequency**, executing basic integer instructions in half a clock cycle.
* **Execution Trace Cache (L1):** Stores up to **12,000 decoded micro-operations** instead of raw instructions, eliminating repeated decoding delays.
* **Hyper-Threading (HT) Technology:** Allows a single physical processor core to appear as **two logical processors** to the operating system, improving multitasking efficiency.
* **Quad-Pumped System Bus (FSB):** Operates at **400 / 533 / 800 MHz** by transferring 4 data words per clock cycle for high memory bandwidth.
* **SSE2 & SSE3 Instruction Sets:** Adds 144 new SIMD instructions to accelerate multimedia, 3D gaming, and audio/video processing.
* **Limitations:** High clock speeds and deep pipelines led to high power consumption and significant heat dissipation.

---

**Part B: Comparison Between 8086 and 80386 Microprocessors**

| S.No | Parameter | 8086 Microprocessor | 80386 Microprocessor |
| --- | --- | --- | --- |
| **1** | **Processor Size** | 16-bit microprocessor | 32-bit microprocessor |
| **2** | **Data Bus** | 16-bit | 32-bit |
| **3** | **Address Bus** | 20-bit ($A_0 - A_{19}$) | 32-bit ($A_0 - A_{31}$) |
| **4** | **Physical Memory** | 1 MB ($2^{20}$ bytes) | 4 GB ($2^{32}$ bytes) |
| **5** | **Virtual Memory** | Not supported | Up to 64 TB ($2^{46}$ bytes) |
| **6** | **Operating Modes** | Single mode (Real Mode only) | 3 modes (Real, Protected, Virtual 8086) |
| **7** | **Clock Frequency** | 5 MHz – 10 MHz | 16 MHz – 40 MHz |
| **8** | **Prefetch Queue** | 6-byte instruction queue | 16-byte instruction queue |
| **9** | **Architecture Units** | 2 units (`BIU` and `EU`) | 6 functional units working in parallel |
| **10** | **Registers** | 16-bit (`AX, BX, CX, DX`, etc.) | 32-bit (`EAX, EBX, ECX, EDX`, etc.) |
| **11** | **Memory Protection** | Not supported | Supported (4 Privilege Rings 0–3) |
| **12** | **Paging & Multitasking** | Not supported | Supported (4 KB pages & hardware TSS) |
| **13** | **Pin Count** | 40 pins (DIP) | 132 pins (PGA) |

Pentium IV introduced the high-frequency NetBurst architecture with Hyper-Threading and Execution Trace Cache, while the evolution from 8086 to 80386 marked the leap from 16-bit real-mode computing (1 MB) to full 32-bit protected-mode computing (4 GB) with built-in paging and multitasking.

---

## SHORT NOTES 
### [[Unit1 Microprocessor Notes.pdf]]
### [[Unit2 8086 Notes.pdf]]
### [[Unit3 ALP Interrupts Timing Notes.pdf]]
### [[Unit4 Memory IO Interfacing Notes.pdf]]
### [[Unit5 80386 Modern Processors Notes.pdf]]
