# Embedded Systems – Study Script

Nov 25, 2026 · @Jess

## The big picture: how to read this script

An embedded system reads the physical world through sensors, decides in software, acts through actuators, and talks to other systems. Each of the nine lectures zooms into one link of that chain. The map below shows which link, so every detail you learn later has a place to go.

[embed: node/bce60446-ed67]

Signals enter on the left, become numbers in the GPIO, ADC and timer peripherals, are processed by the CPU, and leave to the right as switched power or downward as messages.

### How the lectures build on each other

|   |   |   |
|---|---|---|
|Lecture|The question it answers|Builds on|
|1 · Introduction and tools|What is an embedded system, what is inside a microcontroller, how do I program it?|—|
|2 · Programming, digital I/O|How does C code reach the chip, and how does a pin read or drive 0 and 1?|1|
|3 · Digital I/O, extended|How do I react fast, read buttons reliably, and switch large loads safely?|2|
|4 · Timers|How does the chip measure time and generate PWM in hardware?|3 (interrupts)|
|5 · Frequency inputs|How do I read information encoded in pulses: PWM, encoders, mains?|4 (capture)|
|6 · Analog I/O|How do I turn voltages into numbers and back?|4 (timed sampling)|
|7 · Serial protocols|How do chips and devices exchange bytes (UART, SPI, I²C)?|2 (open-drain)|
|8 · CAN and Ethernet|How do devices network, and how do I send multi-byte values?|7|
|9 · Displaying data|How does data reach a human, and how does a receiver find packet boundaries?|7, 8|

All examples run on an STM32 Nucleo-F767ZI board, programmed in C/C++ with the Arduino framework inside VS Code + PlatformIO. Each section below starts with where it fits, explains the ideas with worked examples, and ends with "Check yourself" questions. The last section ties the threads together and collects every formula.

## Lecture 1 · Anatomy of an embedded system, and the toolchain

An embedded system is a computer hidden inside a product, built to do one job reliably and on time. Lecture 1 draws the map for the whole course: the hardware blocks around the microcontroller, what sits inside the microcontroller, and the tools used to program it.

### What makes a system "embedded"

- **Tightly coupled hardware and software**, designed together for one specific function, often a control function.
- **Part of a larger system** (a car, a washing machine), not a general-purpose computer.
- **Firmware**: the user does not program it. The software is fixed at the factory and only rarely updated.
- **Reactive**: it waits for input events and responds to them, mostly without human interaction.
- **Real-time**: many systems must react within a _guaranteed_ time, not just "fast on average". This is why real-time operating systems (RTOS) exist.
- **Networked**: a modern car contains dozens of embedded systems (ECUs, electronic control units). They must talk to each other, so buses such as LIN, CAN, FlexRay and Ethernet matter.

The heart is usually a **microcontroller (µC)**: CPU, memory and peripherals on one single chip. A PC processor, by contrast, needs external RAM, storage and interface chips.

### The hardware around the microcontroller

Every embedded system follows the same chain: sensors → input conditioning → µC → driver stages → actuators. A power supply feeds everything, a communication block links to other systems, and an HMI may link to a human.

|   |   |   |
|---|---|---|
|Block|Job|What the designer worries about|
|Power supply unit|Turn mains (230/400 V AC) or battery (12, 24, 48 V DC) into stable µC voltages (5, 3.3, 1.8, 1.2 V) and protected sensor supplies (5/12/24 V)|Filtering of noise from switching supplies; over-voltage and reverse-polarity protection; monitoring of black-out (sudden loss) and brown-out (slow sag)|
|Input pre-processing|Make sensor signals safe and readable _before_ digitising|Level adaption to 0…3.3/5 V (shifting, amplifying, dividing); low-pass filtering; ESD and transient protection|
|Microcontroller|Implements the system function in software|Choice of CPU, memory and peripherals|
|Driver stages|Make weak µC outputs (3.3 V, a few mA) strong enough for actuators|Amplification with transistors or relays; galvanic isolation; diagnostics (open load, short, over-temperature); EMC; protection|
|Communication|Connect to other ECUs over serial buses|A **transceiver** converts bus levels to logic levels: filtering, emission control, protection, **termination resistors** against reflections, standby with wake-up message|
|HMI|Interface to the user|None (engine ECU), basic (buttons, LEDs), or comfortable (touch display)|

**Inputs** arrive in four physical forms:

- **Resistance**: temperature sensors (NTC, PT100, PT1000), strain gauges. The µC measures the voltage drop across the sensor.
- **Voltage**: thermocouples (about 40 µV/K, so they need amplification), active sensors with 0–5 V or 0–10 V, proximity switches (0 V open / 5 V closed).
- **Current**: active sensors with 4–20 mA. A current survives long cables, and 0 mA instantly reveals a broken wire.
- **PWM / frequency**: the information sits in the frequency or in the ratio of high to low time (Lecture 5).

**Outputs** come in three forms:

- **Digital**: simply switch an actuator on or off.
- **PWM**: switch the full supply on and off with a variable pulse width. The load sees the average, so this is "quasi-analog". The transistor is always fully on or fully off, so losses stay low. Condition: PWM period ≪ reaction time of the load.
- **Analog (DAC)**: a real 0…3.3 V level. The driver stage then works as a linear amplifier and burns power, so it is used only where PWM cannot work.

Remember this argument: "PWM beats analog because of losses". It comes back in Lectures 4 and 6.

**Buses** between ECUs (details in Lectures 7 and 8):

|   |   |   |
|---|---|---|
|Bus|Signal|Data rate|
|LIN|Single wire, referenced to ground, 0–12 V|up to 19.2 kbit/s|
|CAN|Differential, twisted pair|up to 1 Mbit/s (CAN FD: 8 Mbit/s)|
|FlexRay|Differential, twisted pair|up to 10 Mbit/s|
|Ethernet (automotive)|Differential, twisted pair|100 Mbit/s … 1 Gbit/s|
|USB|Differential, twisted pair|USB 2.0: 480 Mbit/s; USB 3.x: 5–20 Gbit/s|

Why differential? Noise couples into both wires equally. The receiver only looks at the _difference_, so the noise cancels out.

**Connections on the board** follow the same logic. Supply lines must be low-impedance. Analog lines need shielding and distance from switching circuits. Digital lines are fairly robust because only two voltage bands count. Short serial buses (SPI, I²C) link chips with few wires but modest speed; parallel buses link fast memory and displays and need careful high-frequency layout.

### Inside the microcontroller

A microcontroller has two halves: the **CPU core** and the **on-chip peripherals**.

**CPU core components**

- **CPU**: its bit width (8, 16, 32, 64) is the width of registers, ALU and data bus. Clock up to a few 100 MHz; the course board runs at 216 MHz. A five-stage pipeline (fetch code, decode, fetch operand, execute, write back) finishes about one instruction per clock. Key registers: program counter, stack pointer, address, data and status registers. Code runs straight from on-chip flash, so there is no boot procedure.
- **Interrupts**: hardware that pauses the running program and jumps into an **ISR** (interrupt service routine) when a chosen event occurs: a pin edge, a timer overflow, a received message. Reaction takes microseconds even at low clock rates. This is the backbone of real-time behaviour (Lecture 3).
- **Reset**: usually a _low-active_ pin, held low until the supply is in range. On the rising edge the reset logic initialises the chip, and the CPU starts at a defined address (often 0x0).
- **Clock**: from an internal RC oscillator (cheap, imprecise) or an external quartz (precise). PLLs (phase-locked loops) derive the clocks for each unit and can change them at runtime. Power consumption is roughly proportional to clock frequency, so you save energy by lowering the clock or switching off unused units.
- **Debug interface**: you write code on a PC but it runs on a different CPU (cross-development). JTAG gives the IDE access to CPU, registers and memory; a USB↔JTAG converter is built into the course board.
- **Memory**: ROM (non-volatile, fixed) and Flash (non-volatile, reprogrammable, slow to write, limited write cycles) hold the code. RAM, usually static RAM built from flip-flops, holds variables and loses them at power-off.

**On-chip peripherals** are dedicated hardware units that work _in parallel_ to the CPU. The CPU talks to them through configuration and data **registers** placed in its address space (memory-mapped), and they report events through interrupts. Chips of one family often share the CPU and differ only in peripherals and memory, so peripherals are the main criterion when you choose a µC.

The peripheral list is also the map of this course:

|   |   |   |
|---|---|---|
|Peripheral|What it does|Lecture|
|GPIO ports|Digital in/out; pins can switch to "alternate functions" of other peripherals|2, 3|
|Timers, capture, compare|Count clock pulses or edges; capture timestamps; generate PWM. Special cases: real-time clock, watchdog|4, 5|
|ADC / DAC|Analog to digital (typically 10 or 12 bit, up to 1 MS/s, few converters multiplexed to many pins) and back|6|
|Serial interfaces|Turn parallel data into a serial bit stream for a protocol, and back|7, 8|
|DMA|Copies data between peripherals and RAM without CPU load, triggered by events|(mentioned)|

### The toolchain used in the course

- **Hardware**: STM32 Nucleo-F767ZI development board with the STM32F767ZI microcontroller and a built-in USB debugger (ST-LINK).
- **Software**: VS Code as editor, the C/C++ Extension Pack for highlighting, and **PlatformIO**, which turns VS Code into a full embedded IDE (build, upload, debug, libraries). Code uses the **Arduino framework** on STM32, which provides `setup()`, `loop()`, `pinMode()`, `digitalWrite()` and similar functions.
- **First program (Blink)**: create a project, write `main.cpp`, click Build, then Upload; LED1 on the board blinks.
- **Debugger**: set a breakpoint, start Run and Debug, continue with F5, add a Watch on a variable, step with Step Over (F10).
- **Serial monitor (CoolTerm)**: the board sends "Hello World!" every 2 s over USB; CoolTerm shows it once you pick the right COM port.
- **Windows upload error**: install the WinUSB driver for "ST-Link Debug (Interface 0)" with the Zadig tool.

**Check yourself:** Why is PWM preferred over a DAC to drive a motor? What is the difference between black-out and brown-out? Why does a bus need a transceiver, and why termination resistors? What does "memory-mapped peripheral register" mean?

## Lecture 2 · From C code to a blinking pin: programming and digital I/O basics

Lecture 2 connects two worlds: how your C code becomes bits in the chip's flash, and how a pin turns a logic 0/1 into a real voltage. Everything later builds on these two foundations.

### How software gets onto the chip

1. **Source code** (C, C++, assembly) in text files: `.c`, `.cpp`, `.asm`. It may itself be generated from a model (UML, Matlab/Simulink), which the course covers later.
2. **Compiler**: translates to the target CPU's instruction set. Output: _relocatable_ object files (`.o`, `.obj`, `.lib`) in which variables and functions still have symbolic addresses.
3. **Linker**: knows the target's memory map (where flash and RAM are). It places every function and variable at a real address. Output: the machine program (`.hex`, `.axf`).
4. **Download**: the program is written into the target's non-volatile memory over a PC↔target link (USB↔JTAG).

An **IDE** bundles these steps: code editor, build (compile + link), download, and debugging (halting at breakpoints and inspecting memory and registers, usually via JTAG).

### What happens after power-on

1. **Reset logic** (hardware, before the CPU runs): sets CPU registers (program counter, stack pointer), clock generation, disables peripheral interrupts, puts ports in a defined state.
2. **Startup code** (first CPU instructions): sets up the interrupt vector table, programs the PLLs for the right clock speeds, initialises application-relevant data, then jumps into `main()`.
3. **main()**: your application.

An embedded `main()` never returns, because there is nothing to return to. Its shape is always the same:

```
void main(void) {
  setup();          // once: configure peripherals
  while (1) {       // or for(;;)
    loop();         // forever: the actual job
  }
}
```

In the Arduino framework `main()` is hidden; you write only `setup()` and `loop()`. Typical `setup()` work: start communication interfaces, define pins as input or output, enable pull-up/pull-down resistors, attach interrupts to their ISRs. A `main.cpp` is ordered as: preprocessor directives → global variables → helper functions and ISRs → `setup()` → `loop()`.

### C essentials you need

- **Preprocessor** (runs before compiling, lines start with `#`): `#include <file.h>` for standard headers such as `Arduino.h`; `#include "file.h"` for your own. `#define NAME expression` replaces the text NAME everywhere.
- **Variables**: a named storage area whose **type** fixes its size and value range. Names use letters, digits and `_`, start with a letter or `_`, no keywords. C is case-sensitive.
- **Arrays**: `int d[3] = {1, 3, 5};`. With `int d[3] = {1};` the remaining elements become 0. `int d[2][3] = {1,2,3,4,5,6};` is a 2-D array.
- **Storage-class keywords**: `const` makes a variable read-only. `static` initialises only once and keeps the value between function calls. `volatile` tells the compiler the value can change outside normal program flow; you need it for variables shared with an ISR (Lecture 3).
- **Control flow**: `if / else if / else`; `switch` with `case …: break;` and `default`; comparison operators `< <= > >= == !=`; loops `for`, `while`, and `do … while` (which runs at least once).
- **Functions**: `return_type name(typed parameters) { … return value; }`. Only one value can be returned; for more, pass pointers.
- **Pointers**: a variable that holds the _address_ of another variable. `int *p = NULL;` declares one, `p = &a;` stores the address of `a`, and `*p` dereferences it (reads or writes `a`). `*p = 6;` therefore sets `a` to 6.

Data type sizes depend on the platform. On the STM32F767ZI:

|   |   |   |
|---|---|---|
|Type|Bytes|Range|
|bool|1|true / false|
|char / unsigned char (= byte)|1|−128…127 / 0…255|
|short|2|−32768…32767|
|int, long|4|−2 147 483 648…2 147 483 647|
|unsigned int, unsigned long|4|0…4 294 967 295|
|float|4|about ±3.4 × 10³⁸|
|double|8|about ±1.8 × 10³⁰⁸|

### GPIO: the pin as a peripheral

Pins are grouped into **ports**. The STM32F767ZI has 11 ports (A…K) of 16 pins each, except port K with 8, so up to 168 I/Os. A pin name like **PF12** means port F, pin 12.

Each port is controlled through registers:

|   |   |
|---|---|
|Register|Purpose|
|GPIOx_IDR|Input data: the current logic level of each input pin|
|GPIOx_ODR|Output data: the level each output pin drives|
|GPIOx_MODER|Mode: input, output, alternate function, or analog|
|GPIOx_OTYPER|Output type: push-pull or open-drain|
|GPIOx_OSPEEDR|Output speed: rise/fall time (low … very high)|
|GPIOx_PUPDR|Switch internal pull-up or pull-down resistors on|
|GPIOx_AFRL / AFRH|Connect the pin to another peripheral (timer, UART, …)|

The Arduino function `pinMode(pin, mode)` writes these registers for you. Modes on STM32: `OUTPUT` (push-pull), `OUTPUT_OPEN_DRAIN`, `INPUT` / `INPUT_FLOATING`, `INPUT_PULLUP`, `INPUT_PULLDOWN`, `INPUT_ANALOG`. Then `digitalWrite()` and `digitalRead()` access the data registers.

### The electrical truth behind 0 and 1

**Outputs.** A logic 1 drives about 3.3 V, a logic 0 about 0 V, both referenced to GND. The levels are only guaranteed up to a maximum current: the harder you load a pin, the more its levels sag.

|   |   |   |
|---|---|---|
|STM32F7, U_DD = 3 V|V_OL max|V_OH min|
|\|I_O\| < 8 mA|0.4 V|2.4 V|
|\|I_O\| < 20 mA (pin maximum)|1.3 V|1.7 V|

The whole port also has a total current limit.

**Push-pull vs open-drain.** A push-pull output actively drives both levels through one transistor to VDD and one to GND. An open-drain output only drives _low_; the high level comes from an external pull-up resistor. Several open-drain outputs can share one wire safely: low always wins ("dominant"), and no two outputs can short each other. Keep this idea in mind for the I²C bus.

**Inputs.** The µC decides 0 or 1 by comparing the voltage with two thresholds:
$V_{IL,max} = 0.39 \cdot U_{DD} - 0.06\,\text{V} \qquad V_{IH,min} = 0.49 \cdot U_{DD} + 0.26\,\text{V}$


At 3.3 V that gives 1.23 V and 1.88 V. Below 1.23 V reads as 0, above 1.88 V as 1. In between is undefined, or a hysteresis band if the input has a Schmitt trigger. Protection diodes limit the allowed range to about −0.3 V … U_DD + 0.3 V; pins marked "5 V tolerant" accept more.

**Schmitt trigger.** A plain comparator has one threshold, so a slow or noisy edge crossing it toggles the output many times. A Schmitt trigger has two: it switches to 1 only above V_IH,min and back to 0 only below V_IL,max. Noise smaller than the gap cannot cause extra toggles.

### Two standard circuits

**Driving an LED.** One LED needs only a few mA, so a pin can drive it directly through a series resistor that limits the current. Take V_f (forward voltage, depends on colour) and I_f (forward current) from the datasheet:

```latex
R_{pre} = \frac{V_{DD} - V_f}{I_f} \qquad P_{R} = (V_{DD} - V_f) \cdot I_f
```

Example: 3.3 V, red LED with V_f = 2.0 V, I_f = 10 mA → R = 130 Ω, so choose the next standard value up (150 Ω). The resistor dissipates about 13 mW.

**Reading a switch.** An open input pin "floats" and reads random values, so a resistor must define the idle level:

|                                  |             |                 |
| -------------------------------- | ----------- | --------------- |
| Circuit                          | Switch open | Switch closed   |
| Pull-up to U_DD, switch to GND   | 1           | 0 (active-low)  |
| Pull-down to GND, switch to U_DD | 0           | 1 (active-high) |

Typical values are 10–100 kΩ. The STM32 has both internally (PUPDR register, or `INPUT_PULLUP` / `INPUT_PULLDOWN`).

### Polling and its limit

The simplest program structure reads inputs, computes, and writes outputs inside `loop()`. This is **polling**. Its weakness: the reaction time equals the duration of one loop pass. When the loop does heavy work, users notice delays above about 50 ms. Interrupts, the topic of Lecture 3, solve this.

**Check yourself:** What does the linker know that the compiler does not? Why must `main()` never end? A pull-up input reads 0 — is the button pressed? Why can open-drain outputs share a wire but push-pull outputs cannot? Compute the resistor for a green LED (V_f = 2.2 V, I_f = 5 mA) on 3.3 V.

## Lecture 3 · Digital I/O, extended: interrupts, bouncing, libraries, power outputs

Lecture 3 fixes the weaknesses of Lecture 2 on both sides of the chip. On the input side, interrupts replace slow polling and debouncing cleans up mechanical buttons. On the output side, transistors and relays let a 20 mA pin switch real loads, and isolation keeps dangerous voltages away from the µC.

### Interrupts: react now, not at the next loop pass

With polling, a long `loop()` means a slow reaction. An **interrupt** lets a peripheral (GPIO pin, timer, serial module, …) break into the program:

1. An event happens (pin change, timer overflow, …) and the peripheral raises an **interrupt request (IRQ)**.
2. If the interrupt is enabled, the CPU finishes its current instruction and leaves `loop()`.
3. It runs the **ISR** linked to that event.
4. When the ISR ends, `loop()` resumes exactly where it stopped.

Advantages: the CPU no longer wastes time reading the pin, and the reaction time is minimal and almost independent of `loop()`. Without interrupts, an embedded system cannot multitask. Not covered in the course: priorities when two interrupts arrive together, and what happens when one arrives during another ISR (queueing, preemption).

In the Arduino framework you attach an ISR in `setup()`:

```
attachInterrupt(digitalPinToInterrupt(PF12), myISR, RISING);
// modes: LOW, HIGH, RISING, FALLING, CHANGE
```

The ISR function must be defined above `setup()`. Practical rules for every ISR: keep it short (set a flag or count, do the heavy work in `loop()`); avoid `delay()` and serial printing inside; declare every variable shared with `loop()` as `volatile`.

### Buttons and bouncing

- **Latching switches** keep their state after you let go (a light switch).
- **Momentary switches (push buttons)** return when released; they exist as _normally open_ and _normally closed_.

Buttons use the same pull-up / pull-down circuits as switches. When you count presses with a rising-edge interrupt, one press often counts several times. The reason is **bouncing**: the metal contacts spring back and forth for a short time, so the pin sees a burst of edges instead of one clean edge.

**Debouncing** options:

- **Hardware**: mechanical damping, or an RC low-pass filter (ideally followed by a Schmitt-trigger input).
- **Software**: after accepting an edge, ignore every further edge for a _debounce interval_. The trade-off: presses faster than that interval are no longer detected.

```
volatile unsigned long count = 0;
volatile unsigned long lastAccepted = 0;
const unsigned long DEBOUNCE_MS = 50;

void buttonISR() {
  unsigned long now = millis();
  if (now - lastAccepted >= DEBOUNCE_MS) {  // first edge of a press
    count++;
    lastAccepted = now;                     // ignore the bounces that follow
  }
}
```

### Using libraries in PlatformIO

Instead of writing the debounce yourself, you can integrate a library such as **Bounce2**. A library is external code: a header (`name.h`) that you `#include <name.h>`, plus a source file (`name.c` / `name.cpp`) that the build must be able to find.

|   |   |   |
|---|---|---|
|Option|How|Consequence|
|1 · Dependency in `platformio.ini`|Add the library under `lib_deps` (the PlatformIO Libraries pane shows the exact line)|PlatformIO downloads it and can update it|
|2 · Copy the files|Put `.h` and `.c/.cpp` into the project's `lib` folder|No change to `platformio.ini`; no automatic updates|

Typical Bounce2 use: create a `Bounce` object, `attach()` it to the pin, set an `interval()`, call `update()` in every `loop()` pass, then ask `rose()` or `fell()`.

### Switching real loads

A pin delivers a few mA at 3.3 V: enough for an LED, not for motors, valves or heaters. Two common switching elements:

|   |   |   |
|---|---|---|
||Relay (electromechanical)|MOSFET (semiconductor)|
|Galvanic isolation|Yes, built in|No|
|On-resistance|Very low|R_DS(on), causes losses|
|AC loads|Yes|Not directly|
|Size, coil energy|Large; coil needs constant power (monostable)|Small, almost no drive power|
|Speed, noise, lifetime|Slow, audible click, contacts wear out|Fast, silent, no wear, PWM-capable|

**Relay circuit.** The pin cannot supply the coil current, so a bipolar transistor or MOSFET switches the coil (a diode across the coil absorbs its switch-off spike).

**MOSFET low-side switch.** The load sits between the supply and the MOSFET's drain; the source goes to GND; the pin drives the gate.

- The µC's high level must be well above the gate threshold V_GS(th). With 3.3 V logic, choose a "logic-level" MOSFET.
- The datasheet curve gives the maximum drain current I_D for a given gate voltage.
- R_DS(on) sets the conduction loss, P = I_D² · R_DS(on).
- A **flyback diode** across the load is needed for inductive loads (motors, coils). An inductor's current cannot stop instantly, so without the diode a high voltage spike destroys the transistor.
- A series gate resistor (R1) reduces the current drawn from the pin but slows switching. A resistor from gate to GND (R2) keeps the MOSFET off while the pin floats, for example during reset.

### Galvanic isolation

Galvanic isolation means two circuits exchange a signal or power with **no conductive connection**, so their grounds may sit at different potentials or voltage levels. It protects people and equipment. Examples: transformers, relays, **optocouplers**.

In the lecture's example circuit, the pin drives the LED inside an optocoupler (referenced to the µC ground). The light switches a phototransistor on the power side, which pulls the MOSFET gate up through R2 (R3 pulls it down otherwise). The MOSFET then switches the load. The two sides share no ground.

**Check yourself:** Describe the four steps of interrupt handling. Why must a variable changed in an ISR be `volatile`? What is the cost of a long debounce interval? Name three advantages of a MOSFET over a relay, and two of a relay over a MOSFET. What happens without a flyback diode when a motor is switched off?

## Lecture 4 · Timers: the chip's sense of time

A timer is a hardware counter that ticks at a known rate, independent of the CPU. With two small extensions it becomes the most versatile peripheral: **capture** turns it into a stopwatch for incoming edges (input side, Lecture 5), and **compare** turns it into a PWM generator (output side, motors, LEDs, inverters).

### The basic timer

The signal path is short:

1. The timer clock f_CK enters a **prescaler** that divides it by N_pre (register TIMx_PSC = N_pre − 1).
2. The divided clock f_cnt drives the **counter register TIMx_CNT** (16 or 32 bit on the STM32F767). If an external pin drives it instead, the timer is called a _counter_.
3. When the counter reaches the **auto-reload register TIMx_ARR**, it restarts and raises an **overflow IRQ** (update event).

[embed: node/1af24a01-c4dc]

The top row is the basic timer. Capture and compare are two extensions that both read the same counter value.

The counter restarts after N_of = ARR + 1 ticks. Up-mode counts 0 → ARR then back to 0; down-mode counts ARR → 0 then reloads ARR. Either way, the time between two overflow interrupts is:

```latex
f_{cnt} = \frac{f_{CK}}{N_{pre}} \qquad \Delta t_{of} = \frac{N_{of}}{f_{cnt}} = \frac{N_{of} \cdot N_{pre}}{f_{CK}}
```

Note: f_CK is not always the CPU clock. The CPU runs at 216 MHz; the timers used in the examples run at 108 MHz.

**Worked example: an interrupt every 1 s at f_CK = 108 MHz.** A 16-bit counter allows at most N_of = 65 536.

1. Smallest prescaler that fits: N_pre = 108 000 000 / 65 536 = 1647.95 → round **up** to 1648, so TIMx_PSC = 1647.
2. Matching overflow count: N_of = 108 000 000 / 1648 = 65 533.98 → 65 534, so TIMx_ARR = 65 533.
3. Check: 65 534 · 1648 / 108 000 000 = 1.000000296 s.

You round N_pre up so that N_of stays below the 16-bit limit, and you choose the largest N_of for the finest resolution.

**Why bother instead of `delay(1000)`?** `delay()` blocks the CPU. A timer interrupt fires on its own, so `loop()` stays free for other work: _non-blocking code_.

```
HardwareTimer *MyTim = new HardwareTimer(TIM2);
MyTim->setPrescaleFactor(1648);      // N_pre
MyTim->setOverflow(65534);           // N_of (TICK_FORMAT)
// or simply: MyTim->setOverflow(1, HERTZ_FORMAT);  // library picks PSC/ARR
MyTim->attachInterrupt(toggleLED_ISR);
MyTim->resume();                     // start; pause() stops, refresh() forces an update event
```

`setOverflow` also accepts `MICROSEC_FORMAT` and `HERTZ_FORMAT`, and `getTimerClkFreq()` returns f_CK.

### Input capture: timestamping edges

In capture mode, an edge on the timer's input pin copies the current TIMx_CNT into a **capture register TIMx_CCRy** (y = channel 1…4). You choose rising, falling or both edges, and an interrupt can fire so the ISR reads the value before the next edge overwrites it.

Pins are fixed per timer channel. Example: PD13 is channel 2 of TIM4.

```
MyTim->setMode(2, TIMER_INPUT_CAPTURE_RISING, PD13);  // or _FALLING, _BOTHEDGE
MyTim->attachInterrupt(2, InputCapture_ISR);
```

The time between two captured counter values N_C1 and N_C2:

```latex
\Delta t = \frac{N_{C2} - N_{C1}}{f_{cnt}}
```

Example: f_CK = 108 MHz, N_pre = 10 800 → f_cnt = 10 kHz, one tick = 100 µs.

**Overflows between the two edges.** The simple formula is only right if the counter did not wrap in between. Count the overflow interrupts in a variable n:

|   |   |
|---|---|
|Case|Formula|
|N_C2 > N_C1|Δt = (N_C2 − N_C1 + n · N_of) / f_cnt|
|N_C2 ≤ N_C1 (at least one wrap)|Δt = (N_of + N_C2 − N_C1 + (n − 1) · N_of) / f_cnt|

Both lines are mathematically the same. The second is rearranged so that no intermediate result goes negative, because the counter values are stored as `unsigned` and a negative difference would wrap to a huge number.

Capture measures time intervals, frequency and duty cycle (Lecture 5). Bouncing inputs corrupt it, so some µCs have input filters; otherwise debounce first. In the example 4_3, a Bounce2-debounced button drives an output pin that is wired to the capture pin.

### Output compare and PWM

In compare mode, hardware compares TIMx_CNT with a **compare register TIMx_CCRy** on every tick and sets an output pin (and optionally an IRQ) from the result. The CPU is not involved at all.

|   |   |
|---|---|
|Mode|Pin behaviour|
|TIMER_OUTPUT_COMPARE_ACTIVE / _INACTIVE|Set HIGH / LOW once when CNT = CCR|
|TIMER_OUTPUT_COMPARE_TOGGLE|Toggle when CNT = CCR|
|TIMER_OUTPUT_COMPARE_PWM1|HIGH while CNT < CCR, LOW otherwise|
|TIMER_OUTPUT_COMPARE_PWM2|LOW while CNT < CCR, HIGH otherwise|
|FORCED_ACTIVE / FORCED_INACTIVE|Always HIGH / always LOW|
|TIMER_DISABLED|No output, interrupt only|

In PWM1 mode the ARR sets the **period** and the CCR sets the **high time**. With N_cmp the compare value:

```latex
T = \frac{N_{of} \cdot N_{pre}}{f_{CK}} \qquad f = \frac{f_{CK}}{N_{of} \cdot N_{pre}} \qquad T_{high} = \frac{N_{cmp} \cdot N_{pre}}{f_{CK}} \qquad DC = \frac{T_{high}}{T} = \frac{N_{cmp}}{N_{of}}
```

```
HardwareTimer *Pwm = new HardwareTimer(TIM1);
Pwm->setMode(1, TIMER_OUTPUT_COMPARE_PWM1, PE9);
Pwm->setOverflow(1000, HERTZ_FORMAT);              // 1 kHz period
Pwm->setCaptureCompare(1, 25, PERCENT_COMPARE_FORMAT); // 25 % duty cycle
Pwm->resume();
```

`setCaptureCompare` also accepts tick, microsecond, Hertz, and 8-bit or 12-bit resolution formats.

**Frequency versus resolution.** N_of sets both the PWM frequency and how many duty-cycle steps exist, so they trade off against each other:

|   |   |   |
|---|---|---|
|N_of (N_pre = 1)|Duty-cycle steps|PWM frequency at f_CK = 108 MHz|
|2|0 %, 50 %, 100 % only|54 MHz (theoretical maximum, f_CK / 2)|
|256|8 bit|421.9 kHz|
|4096|12 bit|26.4 kHz|

**Where PWM is used**: quasi-analog control of DC-motor speed, LED brightness, heater power, DC-DC converters, and inverters that create AC from a battery.

### Counter modes and complementary outputs

- **Up-counting**: 0 → ARR, overflow IRQ at the top.
- **Down-counting**: ARR → 0, underflow IRQ at the bottom.
- **Center-aligned**: up to ARR, then back down to 0, with IRQs at both turning points. The resulting PWM pulses are symmetric about the middle of the period, and one up-down cycle takes about twice as many ticks.

Some timers provide **complementary channels**: a second pin outputs the inverted signal (on the board, TIM1 on PE8/PE9). This drives an **inverter**: each half-bridge has two switches in series between the battery's plus and minus. If both conduct at the same moment, the battery is short-circuited (_shoot-through_). The timer therefore inserts a **dead time** after each edge, during which both outputs are off.

**Sine from PWM**: vary the duty cycle along a sine curve. The load's inductance averages the pulses, so the current follows the sine. This is how an electric car's inverter feeds an AC motor from a DC battery.

**Check yourself:** Compute PSC and ARR for a 10 ms interrupt at 108 MHz. Why round the prescaler up? Why is the second overflow formula written the way it is? What limits the duty-cycle resolution at high PWM frequency? What is dead time for?

## Lecture 5 · Frequency input signals: reading information encoded in time

Many sensors do not output a voltage level; they output pulses, and the information is in _when_ the edges come. Lecture 5 applies the input-capture timer from Lecture 4 to three real cases: a PWM signal, a rotary encoder, and the 50 Hz mains. Along the way it adds pointers for passing data, and the open-collector output.

### Frequency and duty cycle of a PWM signal

Use a timer in input-capture mode. For frequency alone, capturing one edge type is enough. For the duty cycle as well, both edges must raise an interrupt:

- N = counts from one rising edge to the next rising edge → period T.
- N_High = counts from a rising edge to the following falling edge → high time.

```latex
f_{cnt} = \frac{f_{CK}}{N_{pre}} \qquad f_{sig} = \frac{f_{cnt}}{N} \qquad DC\,[\%] = \frac{N_{High}}{N} \cdot 100
```

Timer overflows between edges must be handled exactly as in Lecture 4. Averaging over several periods improves precision but slows down how often new values appear. A practical rule: the result can be no finer than one count, so the relative resolution is about 1/N. Choose f_cnt high enough that N is large, but low enough that overflows stay manageable.

### Pointers in practice: by value vs. by reference

A measurement function naturally produces two results (frequency _and_ duty cycle), but a C function returns only one value. The solution is to pass addresses.

- **By value**: the function gets copies, e.g. `int fct_add(int a, int b)`. It cannot change the caller's variables.
- **By reference**: the function gets addresses, e.g. `int fct_add(int *a, int *b)` with `sum = (*a) + (*b);`, called as `fct_add(&value_1, &value_2)`. Through `*a` it could also _write_ the caller's variable.
- **Arrays are always passed by reference**: the name of an array is the address of its first element. `int f(int *arr, int size)` and `int f(int arr[], int size)` mean the same. Pass the size separately: `sizeof(values) / sizeof(values[0])`.
- `arr[i]` is the same as `*(arr + i)`. Pointer arithmetic steps by the element size, so `arr + 1` moves 4 bytes for an `int` on this chip.

```
void getPwmValues(float *freq, float *dutyCycle) {
  *freq      = f_cnt / (float)N;
  *dutyCycle = 100.0f * N_high / N;
}
// call: float f, dc;  getPwmValues(&f, &dc);
```

### Rotary encoders

A rotary encoder turns the angle of a knob or shaft into digital signals.

|   |   |   |
|---|---|---|
||Absolute encoder|Incremental encoder|
|Output|A unique binary code for every angle|Pulses on channels A and B, 90° phase-shifted; optional SYNC (index) pulse once per revolution|
|Knows its position after power-on|Yes|No, it only sees changes|
|Resolution|N bits → 2^N positions (6 bit = 64, 8 bit = 256)|Steps per revolution|
|Limits|Even multi-turn types count only a finite number of turns|Unlimited turns, but errors accumulate if edges are missed|

**Direction from the phase shift.** In one direction, B rises a quarter period _after_ A; in the other, before. So at a rising edge of A, the level of B tells the direction. In the lecture's convention: rising A with B LOW means clockwise, with B HIGH counter-clockwise. Equivalently, right after any A edge: A ≠ B → clockwise, A = B → counter-clockwise.

**KY-040 example (volume knob).** 20 steps per revolution, so Δφ = 360°/20 = 18°. Channel A is labelled CLK, B is DT, plus a push button SW; pull-ups are not always on the module. The simple approach attaches an interrupt to rising edges of A and adds or subtracts 18° depending on B.

**The trap.** If the knob reverses direction between two rising edges, the next rising edge it sees is a _different physical edge_ (the one that was a falling edge going forward). The count then lands half a step off: the lecture's example computes 18° where the true angle is 27°.

**The fix.** Interrupt on _every_ edge of A and add or subtract Δφ/2 per edge. When a direction change is detected, the first edge is the one just crossed, so do not count it; count from the next edge on. Bonus: the resolution doubles to Δφ/2 = 9°.

**Speed measurement.** An industrial encoder with 600 steps per revolution has Δφ = 0.6° = 0.01047 rad. The angular speed is one step angle per pulse period:

```latex
\omega = \frac{\Delta\varphi}{T} = \Delta\varphi \cdot f
```

So speed measurement _is_ frequency measurement. Example: 1 kHz pulse frequency → ω = 10.47 rad/s = 100 rpm. Counter-clockwise rotation is given a negative sign.

### Open-collector and open-drain outputs

The 600-step encoder has **NPN open-collector** outputs. Its internal electronics drive the base of an NPN transistor whose collector is the output pin:

- Base HIGH → transistor conducts → output pulled to GND.
- Base LOW → transistor off → output floats (undefined).

A **pull-up resistor to the µC's supply** fixes the undefined state; the µC's internal pull-up works too. The key advantage: the high level now comes from the µC side. A 5 V encoder can therefore feed a 3.3 V µC safely. With a FET instead of a bipolar transistor, the same idea is called **open-drain** (compare Lecture 2).

### Measuring the frequency of a sine wave (mains)

To measure the mains frequency you must detect zero crossings, and the µC can only accept small positive voltages. An **optocoupler** solves both and adds galvanic isolation from the lethal mains voltage:

- Mains (through series resistors R1, R2) drives the optocoupler's LED. It lights only during one half-wave.
- During that half-wave the phototransistor pulls the digital input to GND. During the other half-wave a pull-up (R3) holds it HIGH.
- The result is a square wave with the mains period T (20 ms at 50 Hz), which input capture measures as above.

**Check yourself:** Which edges must interrupt to measure duty cycle? Why does a function that returns frequency _and_ duty cycle need pointers? How does an incremental encoder reveal direction? Explain the half-step error at a direction reversal and its fix. Why can an open-collector 5 V sensor connect to a 3.3 V input?

## Lecture 6 · Analog inputs and outputs

Most physical quantities (temperature, position, pressure) are continuous voltages after the sensor. The ADC turns them into numbers; the DAC turns numbers back into voltages. Lecture 6 explains how an ADC works inside, then designs a real temperature measurement from sensor choice to resistor value.

### ADC fundamentals

An ADC discretises a signal twice: in **time** (it takes samples) and in **amplitude** (each sample becomes one of 2^N steps). Its parameters:

- **V_AREF**: reference voltage, the largest measurable voltage (on the board, the internal 3.3 V).
- **V_AGND**: analog ground, the smallest measurable voltage (usually 0 V).
- **Resolution**: set by the bit width N (8, 10, 12, 16 bit).
- **Sample rate**: set by the ADC clock and the cycles one conversion takes.

One step (1 LSB) corresponds to:

```latex
res = \frac{V_{AREF} - V_{AGND}}{2^N} \qquad V_{in} \approx \text{value} \cdot res
```

Examples: 4 V with 2 bit → 4 values, 1 V per step. The STM32F767: 3.3 V with 12 bit → 4096 values, 0.8 mV per step.

How it sits in the chip:

- Many µCs have only one ADC, shared by many pins through an **analog multiplexer**; channels are converted one after another. The STM32F767 has **three 12-bit ADCs**, so it can sample, say, all three phase currents of a 3-phase system at the same instant.
- The multiplexer can connect any input pin or reference to V_IN+ and V_IN−. Measuring a pin against V_AGND is **single-ended** (asymmetric); measuring between two pins is **differential** (symmetric).
- Modes include single conversions on request and automatic continuous scanning of selected channels. Results reach the CPU by interrupt or by **DMA**.
- Bit width and sample rate are configurable and trade off: fewer bits allow a higher maximum sample rate.

### Sample & hold

The voltage must not change while it is being converted, so a **sample & hold** stage freezes it first:

1. Switch S closes; the internal capacitor C_ADC charges to the input voltage. This takes time, because the resistance R_ADC (and the sensor's own source resistance) is not zero.
2. S opens; C_ADC now "holds" the voltage.
3. The conversion runs on the held value.
4. Then the cycle starts again.

### Inside a successive-approximation (SAR) ADC

Most on-chip ADCs use **successive approximation**: a binary search. A comparator compares V_IN with the output of an internal DAC, and the SAR (successive approximation register) decides one bit per clock cycle, from the MSB down.

1. Set the MSB to 1; all other bits 0.
2. If V_IN ≥ V_DAC, keep the bit at 1; otherwise clear it. Then set the next bit to 1.
3. Repeat down to the LSB.

Worked example with V_AREF = 16 V, N = 4 bit (1 V per step), V_IN = 9.7 V:

|   |   |   |   |   |
|---|---|---|---|---|
|Step|Trial code|V_DAC|Comparison|Decision|
|1|1000|8 V|9.7 ≥ 8|keep Bit3|
|2|1100|12 V|9.7 < 12|clear Bit2|
|3|1010|10 V|9.7 < 10|clear Bit1|
|4|1001|9 V|9.7 ≥ 9|keep Bit0 → result **1001 = 9**|

With V_IN = 8.7 V the last comparison fails (8.7 < 9), so the result is 1000 = 8. The ADC always rounds _down_ to the step below.

An N-bit SAR conversion needs N clock cycles plus overhead (sampling, initialisation, data transfer). The STM32F767 datasheet states 3 extra cycles. That is why fewer bits mean faster conversions.

### Example: potentiometer

A potentiometer is a voltage divider. The wiper splits R_POT into R_POT,1 (to Vcc) and R_POT,2 (to GND):

```latex
U_{output} = \frac{R_{POT,2}}{R_{POT,1} + R_{POT,2}} \cdot U_{CC}
```

Uses: volume knobs, accelerator pedals, throttle valves. Two ways to read it:

- **Polling** (`analogRead()` in `loop()`): simple, but blocking. The CPU waits until each conversion is finished.
- **Timer interrupt** triggers each reading: fixed, known sample rate, and the CPU is free in between. The course uses a timer interrupt rather than the ADC's own interrupt, which is hard to configure in PlatformIO (easier in STM32CubeIDE).

### Example: temperature with a thermistor

A fixed series resistor R1 (to U_CC) and a temperature-dependent resistor R2(T) (to GND) form a voltage divider. The ADC reads the middle point:

```latex
U_{ADC} = \frac{R_2(T)}{R_2(T) + R_1} \cdot U_{CC}
```

An NTC thermistor's resistance falls as temperature rises. The datasheet gives a table or the B-parameter model (temperatures in kelvin):

```latex
R(T) = R_N \cdot e^{B \left( \frac{1}{T} - \frac{1}{T_N} \right)}
```

The lecture's sensor: R_N = 10 kΩ at T_N = 25 °C, B = 3950 K, used from 0 to 50 °C. Then R(0 °C) = 33 620.6 Ω and R(50 °C) = 3 588.2 Ω; U_CC = 3.3 V, 12-bit ADC.

**Choosing R1 for best resolution.** The widest voltage swing between T_min and T_max uses the most ADC steps. Cold means high resistance and high voltage, hot means low voltage:

```latex
\frac{\Delta U_{ADC}}{U_{CC}} = \frac{R_2(T_{min})}{R_2(T_{min}) + R_1} - \frac{R_2(T_{max})}{R_2(T_{max}) + R_1}
```

With a = R2(Tmin) − R2(Tmax), b = R2(Tmin) + R2(Tmax), c = R2(Tmin) · R2(Tmax) and x = R1, this simplifies to f(x) = a·x / (x² + b·x + c). Setting the derivative to zero leaves x² = c:

```latex
R_{1,opt} = \sqrt{R_2(T_{min}) \cdot R_2(T_{max})}
```

For the example, √(33 620.6 · 3 588.2) = 10 983 Ω, so 10 kΩ or 12 kΩ from the E12 series.

**Choosing R1 for best linearity.** A linear relation between temperature and ADC value makes the conversion in software simple. Rule of thumb, with T_mean the middle of the range:

```latex
R_1 = R_2(T_{mean}) \cdot \frac{B - 2 T_{mean}}{B + 2 T_{mean}}
```

For the example: 10 kΩ · (3950 − 596.3) / (3950 + 596.3) = 7 377 Ω. Linearity costs some resolution:

|   |   |   |   |   |
|---|---|---|---|---|
|R1|U_ADC at 0 °C|U_ADC at 50 °C|Swing|ADC steps used|
|10 983 Ω (best resolution)|2.487 V|0.813 V|1.675 V|about 2079|
|10 kΩ (E12)|2.543 V|0.871 V|1.672 V|about 2075|
|7 377 Ω (best linearity)|2.706 V|1.080 V|1.626 V|about 2019|

The optimum is flat: a standard value near it loses almost nothing.

### DAC: the way back

A DAC converts a number into a voltage between GND and Vcc. Many µCs have none, because most actuators are driven with PWM instead (Lecture 1: lower losses). The STM32F767 has **two 12-bit DAC outputs**; example 6_3 uses one.

**Check yourself:** What is 1 LSB for a 10-bit ADC at 3.3 V? Walk the SAR steps for V_IN = 5.2 V (16 V, 4 bit). Why does a high-impedance sensor need a longer sampling time? Why is polling an ADC "blocking"? Derive R1,opt and explain why a resistor near it is good enough.

## Lecture 7 · Serial communication: UART, SPI and I²C

As soon as a µC talks to a PC, a sensor chip or another µC, it sends bytes one bit after another over few wires. Lecture 7 first sets out the general problems every serial link must solve (direction, synchronisation, framing, errors), then shows how three standard protocols solve them differently.

### Fundamentals

**Serial vs parallel.** Parallel sends all 8 bits of a byte at once over 8 wires: fast, but costly wiring and timing skew over distance. Serial sends one bit per clock cycle over one wire: a byte takes 8 cycles, but cabling is cheap and simple.

**Direction modes:**

- **Simplex**: one direction only.
- **Half-duplex**: both directions, but only one at a time over a shared line (example: CAN).
- **Full-duplex**: both directions at once over separate Tx and Rx lines (example: UART).

**Synchronisation** is the central problem. The receiver must find each _bit_, each _character_ (usually a byte) and each _frame/message_. Two strategies exist:

- **Inside one assembly** (chips on one board): add control lines, such as a clock line or a frame-select line. That is how SPI and I²C work.
- **Between assemblies** (separate devices): extra wires are expensive, so clock and frame boundaries are encoded _in the bit stream_ itself.
    - **Asynchronous**: sender and receiver have independent clocks and agree on a bit rate beforehand. The receiver re-synchronises at known signal changes, such as a start bit; frames are marked by start/stop sequences, idle phases or special characters (ASCII STX = 0x02, ETX = 0x03).
    - **Synchronous**: the receiver regenerates the sender's clock from the bit stream, which needs a special bit encoding; a sync field marks the start of a frame.

**A serial peripheral** (protocol controller) typically: converts parallel ↔ serial; adds and removes framing; adds and checks error detection; arbitrates who may send. Inside: baud-rate timing, a send buffer and a receive buffer (at least one byte, often a FIFO), and interrupt logic for "received", "sent", "buffer empty" and "error". Some buses (CAN) also need an external **transceiver** that shifts logic levels to bus levels.

### UART: asynchronous, point-to-point

UART (Universal Asynchronous Receiver Transmitter) is on almost every µC; the STM32F767 has 8. It links µC↔µC or µC↔PC, was the basis of the PC's RS232 port, and still underlies LIN and RS485. USART adds an optional clock line for synchronous mode.

**Frame format:**

- The line idles at logic 1 (HIGH).
- A **start bit** (0) marks each byte; its falling edge re-synchronises the receiver.
- Then 5–9 **data bits**, LSB first.
- An optional **parity bit** for error detection: _even_ parity makes the number of 1s (including the parity bit) even, _odd_ makes it odd.
- One or two **stop bits** (1), sometimes 1.5.

Shorthand: **8N1** = 8 data bits, no parity, 1 stop bit, so 10 bits per byte. This is the standard for PC links. 8E1 has 11 bits; 8O2 has 12.

Example: 98 = 0x62 = 0b0110 0010 in 8N1 goes on the wire as: idle 1 · start 0 · 0 1 0 0 0 1 1 0 (LSB first) · stop 1 · idle 1.

**Reading the bits.** The receiver samples with a clock that is a multiple of the baud rate (8× or 16×). It syncs on the falling edge of the start bit, then samples each bit in its middle. Because the two clocks are independent, any rate mismatch shifts the sampling points further with every bit. For a 10-bit frame the lecture sets the total mismatch below 10 %, so each side's clock within ±5 %.

**Errors it can detect:** a single bit error (with parity; two flipped bits may pass), and a framing error (corrupt start or stop bit). Before the first start bit, the line must have been idle for at least one character time. Frame start and end must be defined by higher protocol layers.

**Receive process.** The UART detects the stop bit, stores the byte in its buffer and raises an interrupt; the ISR copies it into an array, and the message is evaluated in the ISR or in `main`. With a one-byte buffer, every byte costs an interrupt, so CPU load grows with data rate.

**Throughput** in 8N1 (10 bits per byte):

|   |   |   |   |
|---|---|---|---|
|Baud rate|Bit duration|Raw (baud/8)|Real 8N1 (baud/10)|
|9 600|104.167 µs|1 200 B/s|960 B/s|
|19 200|52.083 µs|2 400 B/s|1 920 B/s|
|38 400|26.042 µs|4 800 B/s|3 840 B/s|
|57 600|17.361 µs|7 200 B/s|5 760 B/s|
|115 200|8.681 µs|14 400 B/s|11 520 B/s|

**Arduino commands.** On the Nucleo board, UART3 is wired to the USB connector and mapped to the `Serial` object, which is what CoolTerm reads. Another UART needs its own object and, to reach a PC, a UART-to-USB converter.

```
Serial.begin(9600);                  // or Serial.begin(9600, SERIAL_8E1);
HardwareSerial Serial1(PD9, PD8);    // (Rx, Tx) pins from the datasheet
Serial1.begin(115200);
Serial.print(98);     // ASCII text: sends '9','8' = 0x39, 0x38
Serial.println(98);   // same plus CR (0x0D) and LF (0x0A)
Serial.write(98);     // one binary byte 0x62 (shown as 'b' in a terminal)
if (Serial.available() > 0) { char c = Serial.read(); }
// also: readBytes(), readBytesUntil(), readString(), readStringUntil(), setTimeout(ms)
```

**Text or binary?** At 9600 baud (960 B/s), sending 214 with `print` costs 3 bytes (320 values/s), with `println` 5 bytes (192/s, but with a built-in separator), with `write` 1 byte (960/s). A 16-bit value such as 25716 = 0x6474 must be split into two bytes and recombined by the receiver:

```
uint16_t v = 25716;
uint8_t b[2];
b[0] = (uint8_t)v;         // low byte  0x74 = 116
b[1] = (uint8_t)(v >> 8);  // high byte 0x64 = 100
Serial.write(b, 2);
// receiver: v = b[0] | (b[1] << 8);
```

### SPI: fast, four wires, one master

SPI (Serial Peripheral Interface) connects chips on one board in a **master–slave** arrangement. It is synchronous: the master provides the clock on a separate line.

|   |   |
|---|---|
|Line|Meaning|
|MOSI|Master Out, Slave In: master sends data|
|MISO|Master In, Slave Out: slave answers|
|SCLK|Clock, generated by the master|
|SS / CS|Slave/Chip Select, active LOW: picks the slave|

Key figures: up to about 10 Mbit/s (1 Mbit/s is typical), exactly one master, in theory unlimited slaves. In practice each slave needs a CS pin, and every extra device adds capacitance that slows the edges.

**Clock modes.** CPOL sets the idle level of the clock (0 = LOW, 1 = HIGH). CPHA sets which edge samples (0 = first edge samples, second shifts; 1 = first edge shifts, second samples). Both sides must agree:

|   |   |   |
|---|---|---|
|Mode|CPOL|CPHA|
|SPI_MODE0|0|0|
|SPI_MODE1|0|1|
|SPI_MODE2|1|0|
|SPI_MODE3|1|1|

**Several slaves**: either one CS line per slave (parallel), or one CS for a daisy chain where data passes from slave to slave. There is no fixed frame: the number of bits is up to the device; the master usually sends MSB first.

**A transfer, step by step:** the master pulls CS LOW, clocks out its bits on MOSI, and simultaneously clocks in the slave's answer on MISO; then it stops the clock and releases CS (HIGH). In the BME680 sensor example, the master sends register address 0xD0 and the sensor answers with its chip ID 0x61.

```
#include <SPI.h>
SPIClass SPI_1(PA7, PA6, PA5);                       // MOSI, MISO, SCK
SPISettings mySetting(1000000, MSBFIRST, SPI_MODE0);
SPI_1.beginTransaction(mySetting);
digitalWrite(CS_PIN, LOW);                           // any digital pin can be CS
uint8_t id = SPI_1.transfer(0xD0); /* … */
digitalWrite(CS_PIN, HIGH);
SPI_1.endTransaction();
```

The requested clock is approximated: the STM32's SPI divides its base clock (108 MHz for SPI1/4/5/6, 54 MHz for SPI2/3) only by 2, 4, …, 256.

### I²C: two wires, addresses, many masters

I²C (Inter-Integrated Circuit) also links chips on one board, but needs only **SDA** (data) and **SCL** (clock). It is synchronous and half-duplex, and allows several masters, for example several µCs writing to one display.

**Speeds:** 100 kbit/s (standard), 400 kbit/s (fast), 1 Mbit/s (fast plus), 3.4 Mbit/s (high speed), 5 Mbit/s (ultra fast). **Addresses:** 7-bit gives 128 − 16 reserved = 112 slaves; 10-bit gives 1024 − 16 = 1008.

**Electrical trick: open-drain.** Both lines have pull-up resistors to Vcc. Every device can only pull a line LOW, never drive it HIGH (Lecture 2). If anyone pulls LOW, the line is LOW. This makes collisions harmless and lets a receiver answer on the same wire. Before starting, a master checks that the bus is free (SDA HIGH).

**Message format:**

|   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|
|START|Address (7 or 10 bit)|R/W|ACK|Data (8 bit)|ACK|…|STOP|

- **START**: SDA falls while SCL is HIGH. **STOP**: SDA rises while SCL is HIGH.
- **Data bits**: SDA may change only while SCL is LOW; it is read while SCL is HIGH. (That is why START and STOP, which change SDA during SCL HIGH, can never be mistaken for data.)
- **R/W**: 0 = master writes, 1 = master reads.
- **ACK**: after every byte the _receiver_ pulls SDA LOW (ACK = 0). A HIGH there is NACK (1).

**Writing to a slave:** START → address + W → slave ACKs → data byte → slave ACKs (repeat) → STOP.

**Reading from a slave:** START → address + R → slave ACKs → slave sends a byte → master ACKs, or NACKs after the last byte it wants → STOP.

The BME680 example reads its ID register: START, 0x77 + W, ACK, register 0xD0, ACK, **repeated START**, 0x77 + R, ACK, data 0x61, NACK, STOP. The repeated start keeps the bus while switching from writing the register address to reading its content.

```
#include <Wire.h>
TwoWire I2C_1(PB9, PB8);                // SDA, SCL
I2C_1.begin();                          // join as master (begin(addr) = slave)
I2C_1.beginTransmission(0x77);
I2C_1.write(0xD0);                      // register address
I2C_1.endTransmission(false);           // false = repeated start, keep the bus
I2C_1.requestFrom(0x77, 1);             // ask for 1 byte, then STOP
if (I2C_1.available()) { uint8_t id = I2C_1.read(); }
// I2C_1.setClock(400000);  for fast mode
```

### Choosing between them

|   |   |   |   |
|---|---|---|---|
||UART|SPI|I²C|
|Wires (plus GND)|2 (Tx, Rx)|4 + one CS per slave|2 (SDA, SCL)|
|Clock|None, agreed baud rate|Master's SCLK|Master's SCL|
|Duplex|Full|Full|Half|
|Participants|2|1 master, many slaves|Many masters, up to 112 slaves (7-bit)|
|Speed|up to ~115 kbit/s typical|up to ~10 Mbit/s|100 kbit/s … 5 Mbit/s|
|Error check|Parity|None, no ACK|ACK/NACK per byte|
|Typical use|µC↔PC, between devices|Fast sensors, memories, displays|Many slow sensors on one bus|

SPI's pluses: no start/stop overhead, no addressing, about twice I²C's speed, full duplex. Its minuses: more wires, no acknowledgement, no error check, a single master. I²C: two wires, multi-master, ACK, widely used, but slower, one-byte data frames, and more complex logic than SPI.

**Check yourself:** Draw 0x41 as an 8E1 frame. Why does UART need a start bit but SPI does not? What do `print(214)` and `write(214)` put on the wire? Why do I²C lines need pull-ups? Why is a repeated start used when reading a sensor register?

## Lecture 8 · Networks between devices: CAN and Ethernet

UART, SPI and I²C link two devices or chips on one board. Real systems such as cars and machines link many ECUs over metres of cable in a noisy environment. Lecture 8 covers the two networks that do this: **CAN**, the robust vehicle bus, and **Ethernet** with its two transport protocols TCP and UDP. It ends with a practical problem every byte-based link has: how to send multi-byte numbers.

### CAN: Controller Area Network

CAN is the standard bus for ECUs in vehicles (details in the separate lecture on vehicle communication networks).

- **Multi-master**: any node may start sending.
- **Two wires, differential** (CAN_H and CAN_L, twisted pair): very robust against electromagnetic disturbance (Lecture 1).
- **Two bus states** (High-Speed CAN): _recessive_ (logic 1), both wires near 2.5 V and almost no difference; _dominant_ (logic 0), CAN_H pulled up to about 3.5 V and CAN_L down to about 1.5 V.
- **Termination**: a 120 Ω resistor at each end of the bus prevents reflections.

The dominant/recessive idea is the same as I²C's open-drain line: if any node sends dominant, the bus is dominant. This is what lets CAN resolve collisions without losing data (_arbitration_): nodes that send recessive but read back dominant stop sending, so the message with the lower identifier wins.

**Standard frame** (11-bit identifier), in order: start-of-frame bit, identifier (also the priority), RTR bit, control field with the data length code (DLC), **0–8 data bytes**, CRC for error detection, ACK slot, end-of-frame.

**Hardware split.** The STM32F767 contains the CAN _controller_ (protocol, framing, CRC), which has logic-level CAN TX and CAN RX pins. An external _transceiver_, here the SN65HVD230 board, converts those to the differential bus levels.

**Arduino commands** (STM32_CAN library; add `-DHAL_CAN_MODULE_ENABLED` to `build_flags` in `platformio.ini`):

```
#include <STM32_CAN.h>
STM32_CAN CAN_1(CAN1, ALT);              // CAN1 on the alternate pins PB8/PB9
static CAN_message_t CAN_TX_Message, CAN_RX_Message;

void setup() {
  CAN_1.begin();
  CAN_1.setBaudRate(500000);             // e.g. 125000, 250000, 500000
}
void loop() {
  if (CAN_1.read(CAN_RX_Message)) { /* use .id, .len, .buf[] */ }
  CAN_TX_Message.id = 0x123;  CAN_TX_Message.len = 2;
  CAN_TX_Message.buf[0] = 0x11;  CAN_TX_Message.buf[1] = 0x22;
  CAN_1.write(CAN_TX_Message);
}
```

Note that PB8/PB9 are also the I²C1 pins from Lecture 7. A pin can serve only one alternate function at a time.

### Ethernet: TCP vs UDP

On Ethernet the µC gets a MAC address (hardware) and an IP address (network), and exchanges data through **ports**. The key choice is the transport protocol:

- **TCP** (Transmission Control Protocol) is _connection-oriented_. A three-way handshake sets up the connection first. The receiver acknowledges every packet, and the sender repeats any packet without an ACK.
- **UDP** (User Datagram Protocol) is _connectionless_: "fire and forget". No handshake, no ACK; the receiver must check the data itself.

|   |   |   |
|---|---|---|
||TCP|UDP|
|Connection|Three-way handshake|None|
|Delivery|Guaranteed, with ACK and resend|No guarantee, no ACK|
|Order|Packets re-ordered|No re-ordering|
|Flow control|Yes|No|
|Error checking|Advanced|Basic checksum|
|Header|20 bytes|8 bytes|
|Speed|Slower|Faster|
|Typical use|Critical data that must arrive|Real-time data where fresh beats complete|

**TCP in the Arduino framework** (libraries `STM32Ethernet.h` and `LwIP.h`):

```
byte mac[] = {0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED};
IPAddress ip(192, 168, 2, 10);
EthernetServer server = EthernetServer(5000);   // server side: listen on port 5000
EthernetClient client;                          // client side

void setup() {
  Ethernet.begin(mac, ip);
  server.begin();                               // server: start listening
  // client instead: client.connect(serverIp, 5000);
}
void loop() {
  EthernetClient c = server.available();        // server: a client with data?
  if (c && c.available()) { byte v = c.read(); }
  server.write(buf, len);                       // server → clients
  // client: client.available(), client.read(), client.write(buf, len)
}
```

**UDP** additionally needs `EthernetUdp.h`:

```
EthernetUDP udp;
udp.begin(localPort);                           // in setup(), after Ethernet.begin()
udp.beginPacket(destIp, destPort);              // send
udp.write(buf, len);
udp.endPacket();
int n = udp.parsePacket();                      // receive
if (n > 0) { udp.read(recBuf, n); }
```

### Sending numbers byte by byte

UART, CAN and Ethernet all move single bytes. A variable larger than one byte must be split by the sender and rebuilt by the receiver.

**Integers: shift and mask.** Example: 313 = 0b0000 0001 0011 1001.

```
uint16_t value = 313;
uint8_t bytes[2];
bytes[0] = (uint8_t)value;          // low byte:  0011 1001 = 57
bytes[1] = (uint8_t)(value >> 8);   // high byte: 0000 0001 = 1
// receiver:
uint16_t v = (uint16_t)bytes[0] + (uint16_t)(bytes[1] << 8);   // 57 + 256 = 313
```

**Floats: reinterpret the memory.** A float's 4 bytes (IEEE 754) cannot be shifted meaningfully, so you read its memory through a byte pointer (the pointer arithmetic from Lecture 5):

```
float value = 2.547;                 // memory: 0x4023020C
uint8_t *ptr = (uint8_t *)&value;    // view the float as bytes
for (int i = 0; i < 4; i++) bytes[i] = *(ptr + i);   // 0x0C, 0x02, 0x23, 0x40
// receiver:
float v = *((float *)&bytes[0]);     // view the 4 bytes as a float again
```

The STM32 stores the lowest byte first (_little-endian_), so bytes[0] is 0x0C. Both sides must agree on the byte order.

**Check yourself:** What are the dominant and recessive levels on CAN, and why does the lower identifier win? Why does the Nucleo board need an external CAN board? When would you choose UDP over TCP? Split 0x1234 into bytes and rebuild it. Why can't a float be split with shifts?

## Lecture 9 · Displaying data: on the device and on a PC

The last lecture closes the loop: measured data has to reach a human. Two routes exist. A small display is wired to the µC (over I²C or SPI from Lecture 7). Or the data is sent to a PC (over UART, TCP or UDP from Lectures 7 and 8) and plotted there. The second route raises a new question: how does the receiver know where one data packet ends and the next begins?

### Displays connected to the microcontroller

|   |   |   |
|---|---|---|
||LCD 2004|TFT 1.77"|
|Type|Alphanumeric LCD, 4 lines × 20 characters, each a 5×8 dot matrix|Colour TFT, 160 × 128 pixels|
|Interface|I²C, via a PCF8574 port-expander board on the back|SPI, via the ST7735 display controller|
|Supply|VCC = 5 V|—|
|Library|`LiquidCrystal_I2C` (with `Wire.h`)|Arduino `TFT` library (built on Adafruit GFX and ST7735; with `SPI.h`)|
|Extra pins|None beyond SDA/SCL|CS (chip select), DC (data/command select), RST (reset)|

**LCD 2004:**

```
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
LiquidCrystal_I2C lcd(PCF8574_ADDR_A21_A11_A01, 4, 5, 6, 16, 11, 12, 13, 14, POSITIVE);
void setup() {
  lcd.begin(20, 4, LCD_5x8DOTS, PB9, PB8, 400000);  // cols, rows, font, SDA, SCL, I2C speed
  lcd.setCursor(0, 0);                               // column 0, row 0 = upper left
  lcd.print("Hello World");                          // lcd.clear() wipes the screen
}
```

The constructor names the I²C address and how the PCF8574's pins map to the LCD's pins; POSITIVE means the backlight turns on with a HIGH level.

**TFT (ST7735):**

```
#include <SPI.h>
#include <TFT.h>
TFT TFTscreen = TFT(PD14, PD15, PF12);   // CS, DC, RST
void setup() {
  TFTscreen.begin();
  TFTscreen.background(0, 0, 0);        // black
  TFTscreen.stroke(255, 255, 255);      // white lines and text
  TFTscreen.setTextSize(2);
  TFTscreen.text("Hello World", 0, 0);
}
```

Colours are given as 8-bit (R, G, B) triplets. With the course hardware the order is actually (B, G, R): a known quirk of the library or display.

### Sending data to a PC

A PC screen can show far more, so the µC can send its data to a PC program (Matlab in the course; Python would work too). Any link works:

- **UART**: the Nucleo board's built-in UART-to-USB converter makes this the simplest. Example 9_4 sends potentiometer readings.
- **TCP**: the PC (Matlab) opens a TCP _server_; the µC connects as _client_. Once connected, data flows both ways.
- **UDP**: both sides open a UDP socket and the µC just sends.

The example packet carries one measurement in **10 bytes**: a 4-byte timestamp (`unsigned long`, so values can be plotted over time), a 2-byte ADC value (`uint16_t`), and a 4-byte voltage (`float`). The bytes are produced by the splitting techniques from Lecture 8.

### The framing problem, and COBS

The simple receiver counts bytes and rebuilds a value after every 10. If a single byte is lost, every following packet is shifted by one byte. From then on every value is garbage, and the receiver never notices.

The fix is a unique **packet delimiter**. **COBS** (Consistent Overhead Byte Stuffing) uses the byte 0x00 as the delimiter and removes every 0x00 from the data itself:

1. Put one **overhead byte** in front of the data.
2. Replace every 0x00 in the data with the distance to the next 0x00 (or to the end).
3. The overhead byte holds the distance to the first replaced zero.
4. Append 0x00 as the delimiter. Now 0x00 appears only at the end of a packet.

Example: data 0x11 0x22 0x00 0x44 becomes **0x03** 0x11 0x22 **0x02** 0x44 **0x00**. The overhead 0x03 points three bytes ahead, to where the zero was. That byte holds 0x02, which points two bytes ahead, to the delimiter.

For packets this short, COBS always adds exactly 2 bytes (overhead + delimiter), so the 10-byte packet becomes 12. On the µC, the `PacketSerial` library encodes. The PC waits for a 0x00, decodes everything since the previous one, checks plausibility (for example the length), and plots only consistent packets. A lost byte now corrupts one packet instead of all following ones. The UDP example could use COBS the same way, though the course example does not.

**Check yourself:** Why does the LCD need only two signal wires but the TFT five? What happens to a byte-counting receiver after one lost byte? COBS-encode 0x00 0x11 0x00. Why is a timestamp sent with each measurement?

## Putting it all together

The nine lectures are not nine topics. They are one system seen from different sides, and the same few ideas keep coming back. If you understand these threads, the details have somewhere to attach.

### One device, every lecture

Imagine a fan controller that keeps a cabinet at 30 °C:

1. **Startup** (L1, L2): reset logic and startup code run, then `setup()` configures pins, timers, ADC and buses.
2. **Measure temperature** (L6): an NTC thermistor in a voltage divider with R1 ≈ √(R(Tmin)·R(Tmax)), read by the 12-bit SAR ADC.
3. **Sample at a fixed rate** (L4): a timer interrupt triggers each reading, so `loop()` never blocks.
4. **Set-point button** (L2, L3): pull-up input, edge interrupt, software debounce.
5. **Drive the fan** (L3, L4): timer PWM in compare mode switches a logic-level MOSFET with a flyback diode across the motor.
6. **Check the fan speed** (L5): an open-collector encoder with a pull-up; input capture measures its frequency, and ω = Δφ · f.
7. **Report** (L7, L8): temperature and speed are split into bytes and sent over CAN to the vehicle or machine network.
8. **Show it** (L9): an I²C LCD on the device, plus COBS-framed packets over UART to a PC plot.

### Threads that run through the course

|   |   |
|---|---|
|Idea|Where it appears|
|**Pull-ups and "only pull LOW" outputs**|Switch inputs (L2) → open-drain outputs (L2) → open-collector encoders, 5 V sensor on 3.3 V input (L5) → I²C lines and ACK (L7) → CAN dominant/recessive and arbitration (L8)|
|**Who does the waiting: CPU or hardware?**|Polling (L2) → interrupts (L3) → timers instead of `delay()` (L4) → capture timestamps edges in hardware (L4, L5) → ADC polling blocks, timer-triggered sampling does not (L6) → one UART interrupt per byte, or DMA (L1, L7)|
|**Resolution versus speed**|Debounce interval vs fast clicks (L3) → PWM frequency vs duty-cycle steps (L4) → counter rate vs overflows (L5) → ADC bits vs sample rate (L6) → R1 for resolution vs linearity (L6) → text vs binary over UART (L7)|
|**PWM instead of analog**|Low driver losses (L1) → generation with compare mode (L4) → inverters, dead time (L4) → DAC only when needed (L6)|
|**Protect and isolate**|Input conditioning, transceivers (L1) → Schmitt trigger (L2) → flyback diode, optocoupler, relay (L3) → mains via optocoupler (L5) → CAN transceiver, termination (L8)|
|**Synchronisation and framing**|UART start/stop bits (L7) → SPI chip select (L7) → I²C START/STOP conditions (L7) → CAN frame (L8) → COBS delimiter (L9)|
|**Bytes, addresses and pointers**|Pointers (L2) → pass by reference, arrays (L5) → splitting integers (L7, L8) → floats via pointer casts (L8) → 10-byte packets (L9)|
|**Pins have fixed jobs**|Alternate-function registers (L2) → PD13 = TIM4 channel 2 (L4) → PB8/PB9 serve I²C1 _or_ CAN1 (L7, L8) → UART3 on USB (L7)|

### Formula sheet

|   |   |   |
|---|---|---|
|Quantity|Formula|Lecture|
|LED series resistor|R = (V_DD − V_f) / I_f; P = (V_DD − V_f) · I_f|2|
|Input thresholds (STM32F7)|V_IL,max = 0.39·U_DD − 0.06 V; V_IH,min = 0.49·U_DD + 0.26 V|2|
|Counter clock|f_cnt = f_CK / N_pre (N_pre = PSC + 1)|4|
|Overflow period|Δt_of = N_of · N_pre / f_CK (N_of = ARR + 1)|4|
|Capture interval|Δt = (N_C2 − N_C1 + n · N_of) / f_cnt|4|
|PWM|f = f_CK / (N_of · N_pre); DC = N_cmp / N_of|4|
|Signal from capture|f_sig = f_cnt / N; DC = N_High / N|5|
|Encoder|Δφ = 360° / steps; ω = Δφ · f|5|
|ADC step|res = (V_AREF − V_AGND) / 2^N|6|
|Voltage divider|U_out = R_low / (R_high + R_low) · U_CC|6|
|NTC|R(T) = R_N · e^(B·(1/T − 1/T_N)), T in kelvin|6|
|Best-resolution series resistor|R1,opt = √(R(T_min) · R(T_max))|6|
|Best-linearity series resistor|R1 = R(T_mean) · (B − 2T_mean) / (B + 2T_mean)|6|
|UART payload rate (8N1)|bytes/s = baud / 10|7|

### Final self-test

1. Draw the block diagram of an embedded system and name one design concern per block.
2. A button on a pull-up input bounces. Give one hardware and one software fix, with one drawback each.
3. Configure a timer for a 20 kHz PWM with at least 10-bit resolution at f_CK = 108 MHz. Is it possible?
4. A capture timer at 10 kHz reads N_C1 = 60 000 and N_C2 = 500 with one overflow, and N_of = 65 536. What is Δt?
5. Run the SAR algorithm for V_IN = 13.2 V (16 V, 4 bit).
6. Compare UART, SPI and I²C for connecting five sensors on one board.
7. Explain why CAN and I²C can both survive two senders talking at once.
8. Your PC plot shows garbage after a few seconds of UART streaming. Diagnose the cause and fix it.