<b>TILESTORED</b> — Store Tile
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.F3.0F38.W0 4B !(11):rrr:100 TILESTORED sibmem, tmm1</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>AMX_TILE</td>
		<td>Store a tile in sibmem as specified in tmm1.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Tuple</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>A</td>
		<td>N/A</td>
		<td>ModRM:r/m (w)</td>
		<td>ModRM:reg (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction is required to use SIB addressing. The index register serves as a stride indicator. If the SIB
encoding omits an index register, the value zero is assumed for the content of the index register.

This instruction stores a tile source of rows and columns as specified by the tile configuration.

The TILECFG.start_row in the TILECFG data should be initialized to '0' in order to store the entire tile and are set to
zero on successful completion of the TILESTORED instruction. TILESTORED is a restartable instruction and the
TILECFG.start_row will be non-zero when restartable events occur during the instruction execution.

Only memory operands are supported and they can only be accessed using a SIB addressing mode, similar to the
V[P]GATHER\*/V[P]SCATTER\* instructions.

Any attempt to execute the TILESTORED instruction inside an Intel TSX transaction will result in a transaction
abort.

### Operation

```java
TILESTORED tsib, tsrc
start ← tilecfg.start_row
membegin ← tsib.base + displacement
// if no index register in the SIB encoding, the value zero is used.
stride ← tsib.index << tsib.scale
while start < tdest.rows:
    memptr ← membegin + start * stride
    write_memory(memptr, tsrc.colsb, tsrc.row[start])
    start ← start + 1
zero_tilecfg_start()
// In the case of a memory fault in the middle of an instruction, the tilecfg.start_row ← start
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
TILESTORED void _tile_stored(__tile src, void *base, int stride);
```
### Flags Affected

None.

### Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
