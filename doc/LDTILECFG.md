<b>LDTILECFG</b> — Load Tile Configuration
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.NP.0F38.W0 49 !(11):000:bbb LDTILECFG m512</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>AMX_TILE</td>
		<td>Load tile configuration as specified in m512.</td>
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
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

The LDTILECFG instruction takes an operand containing a pointer to a 64-byte memory location containing the
description of the tiles to be supported. In order to configure the tiles, the AMX_TILE bit in CPUID must be set and
the operating system has to have enabled the tiles architecture.

The memory area contains the palette and describes how many tiles are being used and defines each tile in terms
of rows and column bytes. Requests must be compatible with the restrictions provided by CPUID; see Table 3-56
below.

Table 3-56.  Memory Area Layout
<table>
	<tr>
		<td><b>Byte(s)</b></td>
		<td><b>Field Name</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>0</td>
		<td>palette</td>
		<td>Palette selects the supported configuration of the tiles that will be used.</td>
	</tr>
	<tr>
		<td>1</td>
		<td>start_row</td>
		<td>start_row is used for storing the restart values for interrupted operations.</td>
	</tr>
	<tr>
		<td>2-15</td>
		<td>reserved, must be zero</td>
		<td></td>
	</tr>
	<tr>
		<td>16-17</td>
		<td>tile0.colsb</td>
		<td>Tile 0 bytes per row.</td>
	</tr>
	<tr>
		<td>18-19</td>
		<td>tile1.colsb</td>
		<td>Tile 1 bytes per row.</td>
	</tr>
	<tr>
		<td>20-21</td>
		<td>tile2.colsb</td>
		<td>Tile 2 bytes per row.</td>
	</tr>
	<tr>
		<td>...</td>
		<td>(sequence continues)</td>
		<td></td>
	</tr>
	<tr>
		<td>30-31</td>
		<td>tile7.colsb</td>
		<td>Tile 7 bytes per row.</td>
	</tr>
	<tr>
		<td>32-47</td>
		<td>reserved, must be zero</td>
		<td></td>
	</tr>
	<tr>
		<td>48</td>
		<td>tile0.rows</td>
		<td>Tile 0 rows.</td>
	</tr>
	<tr>
		<td>49</td>
		<td>tile1.rows</td>
		<td>Tile 1 rows.</td>
	</tr>
	<tr>
		<td>50</td>
		<td>tile2.rows</td>
		<td>Tile 2 rows.</td>
	</tr>
	<tr>
		<td>...</td>
		<td>(sequence continues)</td>
		<td></td>
	</tr>
	<tr>
		<td>55</td>
		<td>tile7.rows</td>
		<td>Tile 7 rows.</td>
	</tr>
	<tr>
		<td>56-63</td>
		<td>reserved, must be zero</td>
		<td></td>
	</tr>
</table>

If a tile row and column pair is not used to specify tile parameters, they must have the value zero. All enabled tiles
(based on the palette) must be configured. Specifying tile parameters for more tiles than the implementation limit
or the palette limit results in a \#GP fault.

If the palette_id is zero, that signifies the INIT state for both TILECFG and TILEDATA. Tiles are zeroed in the INIT
state. The only legal non-INIT value for palette_id is 1.
Any attempt to execute the LDTILECFG instruction inside an Intel TSX transaction will result in a transaction abort.

### Operation


#### LDTILECFG mem

```java
error ← False
buf ← read_memory(mem, 64)
temp_tilecfg.palette_id ← buf.byte[0]
if temp_tilecfg.palette_id > max_palette:
    error ← True
if not xcr0_supports_palette(temp_tilecfg.palette_id):
    error ← True
if temp_tilecfg.palette_id !=0:
    temp_tilecfg.start_row ← buf.byte[1]
    if buf.byte[2..15] is nonzero:
        error ← True
    p ← 16
    # configure columns
    for n in 0 ... palette_table[temp_tilecfg.palette_id].max_names-1:
        temp_tilecfg.t[n].colsb← buf.word[p/2]
        p ← p + 2
        if temp_tilecfg.t[n].colsb > palette_table[temp_tilecfg.palette_id].bytes_per_row:
            error ← True
    if nonzero(buf[p...47]):
        error ← True
    # configure rows
    p ← 48
    for n in 0 ... palette_table[temp_tilecfg.palette_id].max_names-1:
        temp_tilecfg.t[n].rows← buf.byte[p]
        if temp_tilecfg.t[n].rows > palette_table[temp_tilecfg.palette_id].max_rows:
            error ← True
        p ← p + 1
    if nonzero(buf[p...63]):
        error ← True
    # validate each tile's row & col configs are reasonable and enable the valid tiles
    for n in 0 ... palette_table[temp_tilecfg.palette_id].max_names-1:
        if temp_tilecfg.t[n].rows !=0 and temp_tilecfg.t[n].colsb != 0:
            temp_tilecfg.t[n].valid ← 1
        elif temp_tilecfg.t[n].rows == 0 and temp_tilecfg.t[n].colsb == 0:
            temp_tilecfg.t[n].valid ← 0
        else:
            error ← True// one of rows or colsbwas 0 but not both.
if error:
    #GP
elif temp_tilecfg.palette_id == 0:
    TILES_CONFIGURED ← 0// init state
    tilecfg ← 0// equivalent to 64B of zeros
    zero_all_tile_data()
else:
    tilecfg ← temp_tilecfg
    zero_all_tile_data()
    TILES_CONFIGURED ← 1
```

### Intel C/C++ Compiler Intrinsic Equivalent
```c
LDTILECFG void _tile_loadconfig(const void *);
```
### Flags Affected

None.

### Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
