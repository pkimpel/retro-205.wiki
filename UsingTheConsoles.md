# Using the Control Consoles #

**UNDER CONSTRUCTION**


The ElectroData/Burroughs 205 had two control consoles. The main console, termed the Supervisory Panel or Maintenance Panel, was part of the mainframe cabinet housing the the system's CPU. Below this was a secondary panel, termed the Sub-Maintenance panel, which was usually hidden, stored behind a fold-down shelf. This secondary panel was designed primarily for circuit-level diagnostics and testing, and is not implemented by the retro-205 emulator.

The second console, termed the Control Console or Programmer's Console, was housed in a desk-like structure. The panel on this console repeated many of the registers and indicators of the Supervisory Panel. It also had a number of controls and indicators designed to support running and debugging of programs. This console was optional for systems that did not include paper-tape equipment or the Flexowriter typewriter, but most systems had it.


# The Supervisory Panel #

The Supervisory Panel is the main control panel for the system:

![205 Supervisory Panel](images/SupervisoryPanel.png)

The upper portion of this panel shows the registers and major control toggles (flip-flops) for the system. The lower portion has switches and buttons to control the system, along with some additional lamps showing the system's status.

The entire portion in the lower-left portion of the panel labeled "Test System" is inactive. You can play with the buttons and switches, but they don't do anything. These controls manipulated the low-level electronics of the system for testing and maintenance, but the emulator does not operate at that low a level. The **AUDIBLE ALARM** switch is also non-functional at present.

One set of controls that functions somewhat differently from a real 205 are the power **ON** and **OFF** buttons below the **DC** caption and above and below the green lamp to the right of the controls for the Test System.

  * The **ON** button is presently non-functional and is effectively replaced by the **Start the Emulator** button on the home page.
  * Clicking the **OFF** button will shut down the emulator, close all of the panel and I/O device windows, and re-enable the **Start the Emulator** button on the home page. It is always active, even when the emulated processor is running in continuous mode. Make sure you have saved any output from the I/O devices that you want to keep before powering down the emulator.

The panel on a real 205 had arrays of small push-buttons mirroring the neon lamps. These buttons were used to set or reset individual bits in the registers. To save space on the display, the emulator eliminates these arrays of buttons. Instead, you set bits in the registers by clicking the lamps themselves. Each click on a lamp toggles the state of the corresponding bit in the system.

The displays for the A, B, C, D, and R registers on this panel accurately reflect the contents of their registers. Most of the toggles in the CONTROL register display, however, are not actually used by the emulator in its internal execution of instructions, as most of those toggles affect machine state at a level below which the emulator operates. The emulator makes an attempt to set those toggles somewhat realistically for the purpose of creating an interesting display, but the lamp activity in that register is mostly just for show.

The remainder of the switches, buttons and lights work as they would have on a real 205\. There is a good description of this panel and its use in the _[Burroughs 205 Handbook of Operating Procedures](http://bitsavers.org/pdf/burroughs/electrodata/205/3044-A_B205_Operating_Procedures_Jun60.pdf)_ at bitsavers.org. The following is a summary of these controls and indicators.

## COMPUTER STOP Section ##

This portion of the panel holds status and alarm indicators for the processor:

**OVERFLOW**: This lamp is lit when execution of an instruction causes the Overflow Toggle to be set. This can occur due to arithmetic overflow during integer and floating-point operations, the Overflow on Sign Difference (OSGD, 73) instruction, magnetic tape operations when the control unit or drive is busy or not ready, Cardatron interrogate instructions, and temporarily during some change control (branch) instructions. If the Overflow Toggle is set at the beginning of any instruction that is not one of the conditional-change-of-control instructions (CC, CCR, CCB. CCBR), the processor will halt with the lamp lit. The Overflow Toggle is reset when a conditional-change-of-control instruction is executed, or when the reset button below the lamp is clicked.

**SECTOR**: This lamp is lit and the processor halts when the sector timing track on the drum is out of sync with the sector address counter in the processor. This never happens with the emulator. Because of this, the reset button below the lamp has no function in the emulator.

**CONTROL**: This lamp is lit when the processor executes a STOP (08) instruction or it halts due to overflow (in which case the OVERFLOW lamp is also on). The lamp is turned off when the **START** button on this panel is clicked, the **CONT** (continuous) button on the Control Console is clicked, or the reset button below the lamp is clicked.

**F.C.**: This lamp is lit and the processor halts when a "Forbidden Combination" is detected in one of the registers. A Forbidden Combination is any digit with a binary value greater than nine (i.e., hexadecimal values A-F). Since the 205 did not do parity checking, this served as a basic integrity check on the data. The hardware checked for these bit patterns as digits shifted through the low-order digit in the registers, but the emulator check for them as digits go through the decimal adder -- almost, but not quite the same thing. Forbidden Combinations in the emulator are rare. They are usually caused by invalid input data, especially in magnetic tape image files, but in the past have also occurred due to bugs in the emulator.

**IDLE**: This lamp is lit whenever the processor is not executing in automatic mode. See the **STEP/CONTINUOUS** switch below for more on what this means.

## CLEAR Button ##

This button will clear all registers and internal toggles in the processor. It is always active, even when the processor is running in continuous mode. Clicking this button while the processor is running will cause it to halt.

## TIMING TOGGLE Section ##

The lamps and switch in this section display and affect the execution state of the processor, as determined by the Timing Toggle. There are two such states, "Fetch" and "Execute." In normal operation, the processor alternates between these two states for each instruction:

  * In the Fetch state (toggle=1), the processor fetches the next instruction to be executed from the address in the four low-order digits of the C register. It inserts that instruction into the upper six digits of the C register, and if indicated by the sign digit of the instruction word, applies B-register modification to the instruction's operand address. Finally, the instruction address in the low-order four digits of C is incremented by one.
  * In the Execute state (toggle=0), the processor executes the order code in two high-order digits of the C register.

The Timing Toggle is changed at the _beginning_ of each state, so the lamps in this section of the panel indicate the _next_ state the processor will execute after the current one completes. The buttons below the lamps can be used to set that state. The buttons are always active, even when the processor is running.

The **LOCK/NORMAL** switch controls the alternation between the two states. In the **NORMAL** position, the toggle changes to the next state at the start of the current state. In the **LOCK** position, alternation is inhibited, and the Timing Toggle remains in its current state. Locking the processor in Execute state is useful for entering and executing instructions directly from the panel.

For example, with the processor halted, a memory location can be examined by locking the processor in Execute state, entering a Clear and Add (CAD, 64) instruction in the order-code digits of the C register, and the desired address in the address digits of that register. Pressing the **START** button (see below) will execute that instruction, and load the contents of the address into the A register, but will not attempt to fetch the next instruction in sequence, allowing you to enter another address in the C register and examine that location.

Similarly a location in memory can be modified by entering the new value in the lamps of the A register, entering a Store (ST, 12) or Store And Clear (STC, 02) instruction in C along with the address to be modified, and clicking **START**.

## OPERATION Section ##

The **STEP/CONTINUOUS** switch controls automatic operation of the processor. With the switch in the **CONTINUOUS** position, clicking **START** will cause the processor to begin executing instructions automatically, one after the other. In the **STEP** position, pressing **START** causes the processor to execute only the next Fetch or Execute state, then stop. Each click of **START** executes only the next state. Thus, two clicks are necessary to completely execute an instruction, one for the Fetch state and one for the Execute state.

In the emulator, changing the switch from **CONTINUOUS** to **STEP** while the processor is running in automatic mode will halt the processor.

Note that the setting of the **STEP/CONTINUOUS** switch interacts with the **CONT** and **STOP** buttons on the Control Console and affects which console has control over automatic operation of the processor. See the description of those buttons below for more information.

## MEMORY CONTROL Section ##

The lamps in this portion of the panel reflect internal toggles that control the operation of the memory drum. The emulator attempts to set these lamps realistically during memory access operations:

**MAIN**: This lamp is lit when the main portion of the memory drum (address 0000-3999) is being accessed.

**R/W/M**: This lamp is lit when a write to the main portion of the memory drum is in process.

**R/W/L**: This lamp is lit when a write to one of the high-speed loops on the memory drum (address 4000-7999) is in process.

**WD/BL**: This lamp is lit when block transfer between main memory and one of the loops is in process. It is off for single-word access.

**ACT**: This lamp is lit when any memory access is in process.

**ACCESS**: This lamp is lit when address coincidence on the memory drum has been achieved and the transfer can begin. In the emulator, which models the drum as a Javascript array, there is no delay for address coincidence, so **ACT** and **ACCESS** always act in tandem.

**L/M**: This lamp is lit when the main portion of the memory drum is being accessed.

**L4**: This lamp is lit when the 4000 high-speed loop (address 4000-4999) is being accessed.

**L5**: This lamp is lit when the 5000 high-speed loop (address 5000-5999) is being accessed.

**L6**: This lamp is lit when the 6000 high-speed loop (address 6000-6999) is being accessed.

**L7**: This lamp is lit when the 7000 high-speed loop (address 7000-7999) is being accessed.


# Control Console #

The Control Console is infamous for its appearance as a prop in TV shows such as _Lost in Space_ and _Batman_, and in movies such as _Angry Red Planet_ and _Fantastic Voyage_. It has something of a cult following due to that stage exposure. For most 205 operational purposes you can do the same things from the Control Console you can from the Supervisory Panel, just in a different way. There are a few things that can be done only from the Control Console.

![205 Control Console](images/ControlConsole.png)

This panel echos the major registers and status lamps on the Supervisory Panel. It also has switches and knobs to control breakpoint stops and selection of the paper-tape and Flexowriter I/O devices. This panel is also nicely described in the _Operation Procedures_ manual cited above.

Unlike the Supervisory Panel, and in keeping with the way the 205 worked, the neon lamps for the registers on the Control Console do not respond to clicks. The ability to set registers from this console can only be done through the numeric keypad when the **INPUT** knob is in the **KEYBOARD** position.

The circular knobs on this panel respond to clicks. Each click advances the knob to its next position. When the knob reaches its end position, subsequent clicks move the knob in the reverse direction.

## General Lamps and Controls ##

The **IDLE**, **CONTROL**, **OVERFLOW**, **EXECUTE**, and **FETCH** lamps have the same meaning on the Control Console as they do on the Supervisory Panel. The **CLEAR** and **OVERFLOW RESET** buttons have the same function as on the Supervisory Panel.

The **FC/SA** lamp is a combination of the **F.C.** and **SECTOR** alarm lamps on the Supervisory Panel.

As with the Supervisory Panel, the **AUDIBLE ALARM** switch on the Control Console is presently non-functional.

## OPERATION Section ##

This section of the panel is the most frequently used, as it control starting and stopping the processor.

The **NOT READY** lamp will be lit whenever the **LOCK/NORMAL** switch on the Supervisory Panel is in the **LOCK** position or the **STEP/CONTINUOUS** switch is in the **CONTINUOUS** position. This lamp indicates that the Supervisory Panel is in control. See below for more information.

The **CONTINUOUS** lamp will be lit whenever the **STEP/CONTINUOUS** switch is set to **CONTINUOUS** on the Supervisory Panel or the processor is running in continuous (automatic) mode.

If the **NOT READY** lamp is not lit, the three buttons in the **OPERATION** section of the panel can be used to control the processor:

  * **CONT** (continuous): Clicking this button will start the processor in automatic mode.
  * **STOP**: Clicking this button will stop the processor at the end of the current Fetch or Execute state. The processor can be restarted by clicking either the **CONT** or **STEP** buttons.
  * **STEP** Clicking this button will start the processor for the next Fetch or Execute state only. This button is normally used for single-step debugging. In the emulator, clicking this button while the processor is in automatic mode acts the same as the **STOP** button.

Both the Supervisory Panel and Control Console update approximately every 50ms to show the state of the corresponding toggles in the processor. Note, however, that while both panels display system status in parallel, only one panel at a time could be used to control execution of a program on the 205\. The emulator attempts to reproduce this behavior:

*   In order to operate the system from the Control Console, the **LOCK/NORMAL** and **STEP/CONTINUOUS** switches on the Supervisory Panel must both be in the down position (**NORMAL** and **STEP**). When either of these switches is in the up position, the **NOT READY** lamp on the Control Console will light and the **STEP**, **STOP**, and **CONT** buttons on that panel will be inactive.
*   When running from the Control Console, you must click the **STOP** button on that panel in order to control the system from the Supervisory Panel. The **START** button and **STEP/CONTINUOUS** switch on the Supervisory Panel will not be effective when the system is running continuously from the Control Console.
*   Regardless which panel is currently controlling the execution of a program, the three circular knobs for input, output, and breakpoint selection, the **P.O. SUPPRESS** and **SKIP** switches, and the **CLEAR** and **RESET** buttons on the Control Console are always active.

## BREAKPOINT Controls ##

The format of an instruction word for the 205 is:

> `s vvvp cc aaaa'

where `s` is the sign digit, `vvv` are variant digits used by some I/O instructions for device control, `p` is the _breakpoint digit_, `cc` is the order code, and `aaaa` is the operand address.

The breakpoint digit is used in conjunction with the **BREAKPOINT** knob and the **SKIP** switch to either stop the processor after a certain instruction executes, or to skip execution of a certain instruction. The four bits in this digit form a binary mask with individual bit value of 1, 2, 4, and 8.

If a 1-bit in the low-order three bits of this mask matches the setting of the **BREAKPOINT** knob, the processor will halt after the execution of that instruction and the **BKPT** lamp will be lit. The program can be restarted by pressing the **CONT** or **STEP** buttons. Thus the programmer can place breakpoint halts in the program by setting appropriate bits in the breakpoint digit of selected instruction words.

If the 8-bit in the mask is a 1 and the **SKIP** switch is on, the processor will skip execution of that instruction. It does that by remaining in the Fetch state rather than switching to the Execute state for that instruction, thus loading the next instruction in sequence immediately.

If both the breakpoing and skip conditions are met for a particular instruction word (a breakpoint digit value of 9 is the only legitimate one in this case), execution of that instruction will be skipped, but the processor will halt at the end of the current Fetch state. Restarting the processor will fetch the next instruction in sequence.

## Flexowriter and Paper-Tape Controls ##

In addition to serving as a control panel for the system, the Control Console also held interface circuits for the Flexowriter typewriter and paper-tape devices.

INPUT, OUTPUT, PO SUPPRESS...  (to be continued)


# Running the Pre-Loaded Programs#

The preceding introduction should give you enough information to load the 205 emulator into your browser and operate its controls. Then what?

Just to give the emulator something to do out of the box (read: make the lights blink), the emulated memory is pre-loaded a few small demo programs. The starting addresses for each of these programs are:

* `0000` -- a counter program that runs from main memory and increments the A register.
* `0010` -- a program that runs from the 6000 and 7000 loops and computes square roots, printing the argument and root values to the Flexowriter or paper-tape punch.
* `0020` -- the classic Hello World program, outputting to the Flexowriter or paper-tape punch.
* `0100` -- the same square root program as at `0010`, but which runs from main memory instead of the high-speed loops. This means it runs slower.
* `0300` -- the same square root program modified to use floating point arithmetic. Floating point numbers are represented as _seemmmmmmmm_, where "_s_" is the sign digit, "_ee_" is the exponent biased by 50, and "_mmmmmmmm_" is the mantissa with the decimal point to the left of the first digit. The number `2.23602` (or `0.223602E+01`) is represented in the 205 as `+5122360200`.

To run one of these programs:

  1. Click the **CLEAR** button on the Supervisory Console.
  1. Make sure the **LOCK/NORMAL** switch is set to **NORMAL** and the **STEP/CONTINUOUS** switch is set to **CONTINUOUS**.
  1. Enter a Change Unconditional (branch) op code (`20`) in the **ORDER** field of the C register, and the starting address in the **ADDRESS** field of the C register. Simply click the lamps in the registers to set the appropriate bit patterns.
  1. All digits are in BCD, with the low-order bit of the digits in the bottom row of the register lamps. The value of the **CONTROL COUNTER** field of the C register is immaterial.
  1. Make sure the **EXECUTE* lamp is lit; if it is not, press the button below it to place the processor in the Execute state.
  1. Press the **START** button to begin execution.

The following screen shot shows the panel as it should be set to run the Hello World program at address `0020`:

![Set up to branch to address 0020](images/CU-0020-Setup.PNG)]

Alternatively, you can start one of these programs from the Control Console as follows:

  1. Make sure the **LOCK/NORMAL** and **STEP/CONTINUOUS** switches on the Supervisory Panel are set as described above.
  1. Click the **CLEAR** button on either panel.
  1. Make sure the **INPUT** knob on the Control Console is set to **KEYBOARD**.
  1. Click the **CONT** button on the Control Console. The orange **KEYBOARD** annunciator below the **INPUT** knob should light.
  1. On your workstation keyboard, enter the following 11 digits: `6000020xxxx`, where `xxxx` is the starting address of the program you wish to run. You will see the digits shift into the D register as you type. If you make a mistake, just start over -- the earlier digits will simply shift off the left end of the D register.
  1. Press the Enter key on your workstation keyboard to start the program.

The sign digit of six you entered causes the word in the D register to be interpreted as an instruction rather than as data.

All of these programs, except Hello World, run continuously until they are halted by either flipping the **STEP/CONTINUOUS** switch to **STEP**, pressing **CLEAR**, or powering off the emulator. Hello World prints its message once and then halts with the **CONTROL** and **IDLE** lamps lit.
