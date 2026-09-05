# NESpipes FCEUX LUA Scripts
Development scripts to help with NESpipes Engine NES game development.

## [NESpipes_Spoofer.lua](/tools/FCEUX/NESpipes_Spoofer.lua)
![spoofer](/assets/media/FCEUX_spoofer.png)

This script currently spoofs bytes written by the NES ROM to a given address (`NESPIPES_CMD_PORT`), and prints out relevant debugging information respective of the bytes it spoofs.

Address `$4028` is treated as a streamed command port  for the NES to send instructions to the NESpipes Peripheral Interface Controller (PIC).

The output console when using this LUA script acts as a dissassembler to inspect the SkyASM assembly instructions that are streamed by the NES, formatted as so:

PC   | Address | Opcode (Hex) | Operand(s) | Opcode Mnemonic
-----|---------|--------------|------------|----------------

For example, the output console from the embedded image above would look like:

PC   | Address | Opcode (Hex) | Operand(s) | Opcode Mnemonic
-----|---------|--------------|------------|----------------
C564 | 4028    | 00           |            | RST
C569 | 4028    | 01           |            | AON
C573 | 4028    | 11           | FF         | LDR
C57D | 4028    | 12           | 00         | LDG
C587 | 4028    | 13           | 00         | LDB
C58C | 4028    | 10           |            | RGB