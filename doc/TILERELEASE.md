<b>TILERELEASE</b> — Release Tile
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.NP.0F38.W0 49 C0 TILERELEASE</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>AMX_TILE</td>
		<td>Initialize TILECFG and TILEDATA.</td>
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
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction returns TILECFG and TILEDATA to the INIT state.

Any attempt to execute the TILERELEASE instruction inside an Intel TSX transaction will result in a transaction
abort.

### Operation

```java
zero_all_tile_data()
tilecfg ← 0// equivalent to 64B of zeros
TILES_CONFIGURED ← 0
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
TILERELEASE void _tile_release(void);
```
### Flags Affected

None.

### Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
