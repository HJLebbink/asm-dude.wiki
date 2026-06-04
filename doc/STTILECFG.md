<b>STTILECFG</b> — Store Tile Configuration
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 49 !(11):000:bbb STTILECFG m512</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>AMX_TILE</td>
		<td>Store tile configuration in m512.</td>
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
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

The STTILECFG instruction takes a pointer to a 64-byte memory location (described in Table 3-56 in the “LDTI-

tion of the tiles that were configured. In order to configure tiles, the AMX_TILE bit in CPUID must be set and the
operating system has to have enabled the tiles architecture.

If the tiles are not configured, then STTILECFG stores 64B of zeros to the indicated memory location.

Any attempt to execute the STTILECFG instruction inside an Intel TSX transaction will result in a transaction abort.

### Operation


#### STTILECFG mem

```java
if TILES_CONFIGURED == 0:
    //write 64 bytes of zeros at mem pointer
    buf[0..63] ← 0
    write_memory(mem, 64, buf)
else:
    buf.byte[0] ← tilecfg.palette_id
    buf.byte[1] ← tilecfg.start_row
    buf.byte[2..15] ← 0
    p ← 16
    for n in 0 ... palette_table[tilecfg.palette_id].max_names-1:
        buf.word[p/2] ← tilecfg.t[n].colsb
        p ← p + 2
    if p < 47:
        buf.byte[p..47] ← 0
    p ← 48
    for n in 0 ... palette_table[tilecfg.palette_id].max_names-1:
        buf.byte[p++] ← tilecfg.t[n].rows
    if p < 63:
        buf.byte[p..63] ← 0
    write_memory(mem, 64, buf)
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
STTILECFGvoid _tile_storeconfig(void *);
```
### Flags Affected

None.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
