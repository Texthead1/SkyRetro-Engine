# NESpipes Hardware

The NESpipes Peripheral Interface Controller (PIC) is a theoretical extension device for the NES that gives ROMs the ability to interface with USB peripheral devives. Address lines `4020`-`4FFF` are routed specifically to the PIC, but mirrors exist along this address space.

NESpipes is designed to have specific implementations per supported USB peripheral device in mind to optimize communications for the NES, offloading as much work as possible while retaining maximum control. The current design for NESpipes is built around interfacing with NFC communicators, LEDs, and speakers - specifically made to achieve communications to a Skylanders Portal of Power from an NES ROM, but could be modified in future to support more USB devices if ROMs are required to use them.

Due to the philosophy behind the design being so closely related to interfacing with the 3 aformentioned points, the NESpipes Peripheral Interface Controller has 3 registers: `R`, `G`, and `B`.

## Addresses

Work in Progress:

Address | Name                | Description
--------|---------------------|------------
...     | ...                 | ...
4028    | `NESPIPES_CMD_PORT` | See below

### `NESPIPES_CMD_PORT`
Address `4028` corresponds to the NESpipes Command Port. Byte-level semantic instructions are to be streamed to this port by the NES ROM to communicate with the desired peripheral device.

# SkyASM
SkyASM is an DLS designed for writing instructions to control peripherals through the command port `4028` to allow developers to control peripherals through writing mneumonics instead of working with raw opcode bytes. SkyASM is contained within `.ssa `files (SkyASM Source Assembly) and are compiled down by the skysa assembler into the corresponding byte-level semantic instructions, which are then wrapped in 6502 asm to stream each byte over the port. The PIC then interprets the byte-level instructions and responds accordingly.

Instructions either execute internal logic (modifying registers, clearing buffers, etc) or external logic (peripheral LEDs, speakers, etc).

An example SkyASM script for initializing a Skylanders Portal of Power:
``` asm
_portal_init:
    rst
    aon
    ldr #$FF
    ldg #$00
    ldb #$00
    rgb
```

The above script would be compiled into the following bytes:
```
00      ; rst
01      ; aon
11      ; ldr opcode
FF      ; ldr operand
12      ; ldg opcode
00      ; ldg operand
13      ; ldb opcode
00      ; ldb operand
10      ; rgb
```

These are then wrapped inside of 6502 asm to write the bytes to address `4028`. The final output to be linked by cc65 would look like so
``` asm
.export _portal_init

.segment "CODE"

; callable in C as "void _portal_init(void);"
_portal_init:
    lda #$00
    sta $4028
    lda #$01
    sta $4028
    lda #$11
    sta $4028
    lda #$FF
    sta $4028
    lda #$12
    sta $4028
    lda #$00
    sta $4028
    lda #$13
    sta $4028
    lda #$00
    sta $4028
    lda #$10
    sta $4028
    rts
```

Native 6502 assembly and NES registers can also be written inside of and taking advantage of by `.ssa` files to easily create loops and functions interfacing with NES hardware without needing to create external assembly files:
``` asm
_testing:
.native
    ldx #$0A
loop:
.endnative
    ldr 'X'
.native
    dex
    bne loop
.endnative
```

The output would look like so:
``` asm
.export _testing

.segment "CODE"

; callable in C as "void _testing(void);"
_testing:

    ; native assembly block
    ldx #$0A
    loop:
    ; end of native assembly

    lda #$11
    sta $4028
    stx $4028

    ; native assembly block
    dex
    bne loop
    ; end of native assembly

    rts
```

## Writing SkyASM Assembly

### Addressing Modes
#### Immediate value 
Prepending the operand with `#` indicates an immediate value.
- e.g., `LDR #$40` would load `0x40` into the R register

#### Value from address
Not prepending `#` to the value, or not using a register, loads the value from the address.
- e.g., `LDB $80` would load the value at address `0x80` into the B register

#### NES Register Addressing
Instead of an integer, the operand can be substituted for one of the three NES registers, `A`, `X`, and `Y`.

`'A'`/`'X'`/`'Y'` or `"A"`/`"X"`/`"Y"` loads the value in the respective register.
- e.g., `LDG 'X'` would load the value stored in the `X` register into the G register

> [!Note]
> Prepending the integer value with a `$` indicates hex, and `%` indicates binary. Otherwise, the value is treated as base-10. Negative base-10 numbers are also supported.

## Opcodes

Opcode (Hex) | Size | Mnemonic                                 | Information
-------------|------|------------------------------------------|------------
00           | 1    | RST (**R**e**s**e**t**)                  | Reset the connected peripheral
01           | 1    | AON (**A**ntenna **On**)                 | Enable the NFC field antenna of the connected peripheral
10           | 1    | RGB (Set LED **R**ed **G**reen **B**lue) | Set the RGB of the peripheral's LED based on the R, G, and B registers
11           | 2    | LDR (**L**oa**d** into **R**)            | Load a value into the R register
12           | 2    | LDG (**L**oa**d** into **G**)            | Load a value into the G register
13           | 2    | LDB (**L**oa**d** into **B**)            | Load a value into the B register
14           | 1    | RGBL (**RGB** **L**eft)                  | If supported, set the peripheral's left LED based on the R, G, and B registers
15           | 1    | RGBR (**RGB** **R**ight)                 | If supported, set the peripheral's right LED based on the R, G, and B registers
16           | 1    | RGBT (**RGB** **T**rap)                  | If supported, set the peripheral's Trap Slot LED based on the R register
18           | 4    | COL (Set LED to **Col**or)               | Set the RGB of the peripheral's LED based on the operands (RGB order)
19           | 4    | COLL (**Col**or **L**eft)                | If supported, set the peripheral's left LED based on the operands (RGB order)
1A           | 4    | COLR (**Col**or **R**ight)               | If supported, set the peripheral's right LED based on the operands (RGB order)
1B           | 2    | TRP (Set **Tr**a**p** Slot)              | If supported, set the peripheral's Trap Slot LED based on the operand
20           | 1    | SON (**S**peaker **On**)                 | If supported, activates the sound/speaker on the peripheral
28           | 2    | VIB (Set **Vib**rancy)                   | If supported, configure Trap Slot vibrancy tolerance (higher value = louder audio needed to make the LED glow)
30           | 2    | ELM (**El**e**m**ent)                    | Set the peripheral's LED based on a given elemental index ([see more](#elemental-color-index))
31           | 1    | ELER (**El**ement **E**a**r**th)         | Set the peripheral's LED to the corresponding RGB for the Earth element
32           | 1    | ELWA (**El**ement **Wa**ter)             | Set the peripheral's LED to the corresponding RGB for the Water element
33           | 1    | ELAI (**El**ement **Ai**r)               | Set the peripheral's LED to the corresponding RGB for the Air element
34           | 1    | ELFI (**El**ement **Fi**re)              | Set the peripheral's LED to the corresponding RGB for the Fire element
35           | 1    | ELLF (**El**ement **Li**fe)              | Set the peripheral's LED to the corresponding RGB for the Life element
36           | 1    | ELDE (**El**ement Un**de**ad/**De**ath)  | Set the peripheral's LED to the corresponding RGB for the Undead element
37           | 1    | ELMG (**El**ement **M**a**g**ic)         | Set the peripheral's LED to the corresponding RGB for the Magic element
38           | 1    | ELTC (**El**ement **T**e**c**h)          | Set the peripheral's LED to the corresponding RGB for the Tech element
39           | 1    | ELLT (**El**ement **L**igh**t**)         | Set the peripheral's LED to the corresponding RGB for the Light element
3A           | 1    | ELDR (**El**ement **D**a**r**k)          | Set the peripheral's LED to the corresponding RGB for the Dark element
3B           | 1    | ELKS (**El**ement **K**ao**s**)          | Set the peripheral's LED to the corresponding RGB for the Kaos element
60           | 1    | INR (**In**crement **R**)                | Increment the value in the R register by 1
61           | 1    | ING (**In**crement **G**)                | Increment the value in the G register by 1
62           | 1    | INB (**In**crement **B**)                | Increment the value in the B register by 1
70           | 2    | WAIT (**Wait** ticks)                    | Wait a given amount of ticks (tick is equal to a frame - 60hz), instructions avoid this wait time unless prepended by the BUF instruction
74           | 1    | BUF (**Buf**fer Instruction)             | Add the next instruction to the buffer. If there is no wait duration, the next instruction will execute immediately
78           | 1    | CBUF (**C**lear **Buf**fer)              | Clear the instruction buffer
7A           | 1    | NOW (Execute **Now**)                    | Clear the wait time to execute the buffered instructions. Any buffered instructions will execute immediately
81           | 1    | AOFF (**A**ntenna **Off**)               | Disable the nfc field antenna of the connected peripheral
94           | 2    | FLL (**F**ade **L**ED **L**eft)          | If supported, set the peripheral's left LED based on the R, G, and B registers, with a fade duration (tick is equal to a frame - 60hz)
95           | 2    | FLR (**F**ade **L**ED **R**ight)         | If supported, set the peripheral's right LED based on the R, G, and B registers, with a fade duration (tick is equal to a frame - 60hz)
98           | 1    | BCOL (**B**asic **Col**or Cycle)         | If supported, set the peripheral's LED to revert to its basic hardware color cycle
A0           | 1    | SOFF (**S**peaker **Off**)               | If supported, deactives the sound/speaker on the peripheral
E0           | 1    | DER (**De**crement **R**)                | Decrement the value in the R register by 1
E1           | 1    | DEG (**De**crement **G**)                | Decrement the value in the G register by 1
E2           | 1    | DEB (**De**crement **B**)                | Decrement the value in the B register by 1
F0           | 1    | WAIL (Fetch **Wai**t **L**ength)         | Get the amount of wait ticks remaining, fetch via `NESPIPES_CMD_OUT`
F4           | 1    | BUFL (Fetch **Buf**fer **L**ength)       | Get the amount of instructions in the buffer, fetch via `NESPIPES_CMD_OUT`
FA           | 1    | NOP (**N**o **Op**eration)               | No operation

## Byte-Level Instruction Encoding
The SkyASM byte-level semantic instructions are constructed in hex as so:

Bits | Meaning
-----|--------
0-3  | Action (0-15)
4-6  | Category (0-7)
7    | Logical alternate flag

This structure gives each category up to 16 actions, and each action has 2 logical variants (primary and alternate).

### High Nibble
The high nibble is divided into:

#### Logical Alternate flag (bit 7)
- `0` uses the primary category
- `1` uses the alternate category

The alternate category contains logically relevant alternatives, either inverted or complimentary instructions. For example:
- `60` (`0110 0000`) is INR (increment R register)
- `E0` (`1110 0000`) is DER (decrement R register)
    - Both share the same category, and have the same action, but differ in bit 7

#### Categories (bits 4-6)
ID  | Category
----|---------
000 | System/Peripheral Control
001 | LEDs/Visual Output
010 | Speakers/Audio Output
011 | Peripheral Reserved (Skylander Portal of Power)
100 | Peripheral Reserved
101 | Peripheral Reserved
110 | Register Arithmetic
111 | PIC Control

#### Low Nibble
The lower nibble selects the action within the category.

Examples from category `001` (LEDs/Visual Output):

Opcode (Hex) | Mnemonic | Category | Action
-------------|----------|----------|-------
10           | RGB      | 010      | 0000
11           | LDR      | 010      | 0001
12           | LDG      | 010      | 0010
13           | LDB      | 010      | 0011
18           | COL      | 010      | 1000
98           | BCOL     | 010      | 1000

Note that `18` and `98` share the same action (`1000`), but differ in bit 7.

# Device Specific Implementations
## Skylanders Portal of Power

### Elemental Color Index
The PIC's firmware itself contains RGB entries for each element, so that the peripheral's LED can be changed to a predefined color based on element. This primarily exists for keeping elemental color consistency if the PIC's firmware is being simulated and/or embedded inside of another project that houses its own elemental colors.

Each element has a given numerical value.
ID | Element
---|--------
00 | None
01 | Earth
02 | Water
03 | Air
04 | Fire
05 | Life
06 | Undead
07 | Magic
08 | Tech
09 | Light
0A | Dark
0B | Kaos

As an example, using the instruction `ELM #$04` would give the same outcome as `ELFI` (set LED to the Fire element color).

Using `ELM #$00` will likely set the LED to RGB `#000000`, unless a proper entry is added to the firmware for element `0`. Using values above `0B` is normally undefined behavior and will do nothing.

Additional elements can be taken advantage of with this system, given:
- A new color entry is made for said additional element (e.g. `#$OC`)
- The new entry is correctly called by the NES ROM
    - e.g., `ELM #$0C` to set the peripheral's LED to the aforementioned new color entry

> [!NOTE]
> The PIC interprets the byte-level instruction for the elements by the high and low nibbles independently. This means that the byte-level instructions `3C`-`3F` would correlate to the same outcome as `ELM #$0C`-`ELM #$0F`. These are illegal instructions, but can be taken advantage of regardless.