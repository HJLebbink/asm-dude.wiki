<b>CRC32</b> — Accumulate CRC32 Value
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>1</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64-Bit Mode</b></td>
		<td><b>Compat/ Leg Mode</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F2 0F 38 F0 /r</td>
		<td>CRC32 r32, r/m8<sup>1</sup></td>
		<td>RM</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Accumulate CRC32 on r/m8.</td>
	</tr>
	<tr>
		<td>F2 0F 38 F1 /r</td>
		<td>CRC32 r32, r/m16</td>
		<td>RM</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Accumulate CRC32 on r/m16.</td>
	</tr>
	<tr>
		<td>F2 0F 38 F1 /r</td>
		<td>CRC32 r32, r/m32</td>
		<td>RM</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Accumulate CRC32 on r/m32.</td>
	</tr>
	<tr>
		<td>F2 REX.W 0F 38 F0 /r</td>
		<td>CRC32 r64, r/m8</td>
		<td>RM</td>
		<td>Valid</td>
		<td>N.E.</td>
		<td>Accumulate CRC32 on r/m8.</td>
	</tr>
	<tr>
		<td>F2 REX.W 0F 38 F1 /r</td>
		<td>CRC32 r64, r/m64</td>
		<td>RM</td>
		<td>Valid</td>
		<td>N.E.</td>
		<td>Accumulate CRC32 on r/m64.</td>
	</tr>
</table>

NOTES:
1. With a REX prefix in 64-bit mode, attempts to access AH, BH, CH, or DH will instead access SPL, DIL, BPL, or SIL, respectively.

### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>RM</td>
		<td>ModRM:reg (r, w)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

Starting with an initial value in the first operand (destination operand), accumulates a CRC32 (polynomial
11EDC6F41H) value for the second operand (source operand) and stores the result in the destination operand. The
source operand can be a register or a memory location. The destination operand must be an r32 or r64 register. If
the destination is an r64 register, then the 32-bit result is stored in the least significant double word and
00000000H is stored in the most significant double word of the r64 register.

The initial value supplied in the destination operand is a double word integer stored in the r32 register or the least
significant double word of the r64 register. To incrementally accumulate a CRC32 value, software retains the result
of the previous CRC32 operation in the destination operand, then executes the CRC32 instruction again with new
input data in the source operand. Data contained in the source operand is processed in reflected bit order. This
means that the most significant bit of the source operand is treated as the least significant bit of the quotient, and
so on, for all the bits of the source operand. Likewise, the result of the CRC operation is stored in the destination
operand in reflected bit order. This means that the most significant bit of the resulting CRC (bit 31) is stored in the
least significant bit of the destination operand (bit 0), and so on, for all the bits of the CRC.

### Operation


#### Notes:

```java
    BIT_REFLECT64: DST[63-0] = SRC[0-63]
    BIT_REFLECT32: DST[31-0] = SRC[0-31]
    BIT_REFLECT16: DST[15-0] = SRC[0-15]
    BIT_REFLECT8: DST[7-0] = SRC[0-7]
    MOD2: Remainder from Polynomial division modulus 2
```
```java
CRC32 instruction for 64-bit source operand and 64-bit destination operand:
CRC32 instruction for 32-bit source operand and 32-bit destination operand:
CRC32 instruction for 16-bit source operand and 32-bit destination operand:
CRC32 instruction for 8-bit source operand and 64-bit destination operand:
CRC32 instruction for 8-bit source operand and 32-bit destination operand:
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
unsigned int _mm_crc32_u8( unsigned int crc, unsigned char data )
unsigned int _mm_crc32_u16( unsigned int crc, unsigned short data )
unsigned int _mm_crc32_u32( unsigned int crc, unsigned int data )
unsigned __int64 _mm_crc32_u64( unsigned __int64 crc, unsigned __int64 data )
```
### SIMD Floating-Point Exceptions

None.

### Protected Mode Exceptions

<p>#GP(0)
If a memory operand effective address is outside the CS, DS, ES, FS or GS segments.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#PF (fault-code)
For a page fault.
<p>#AC(0)
If alignment checking is enabled and an unaligned memory reference is made while the
current privilege level is 3.
<p>#UD
If CPUID.01H:ECX.SSE4_2[20] = 0.
If LOCK prefix is used.

### Real-Address Mode Exceptions

<p>#GP(0)
If any part of the operand lies outside of the effective address space from 0 to 0FFFFH.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#UD
If CPUID.01H:ECX.SSE4_2[20] = 0.
If LOCK prefix is used.

### Virtual 8086 Mode Exceptions

<p>#GP(0)
If any part of the operand lies outside of the effective address space from 0 to 0FFFFH.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#PF (fault-code)
For a page fault.
<p>#AC(0)
If alignment checking is enabled and an unaligned memory reference is made.
<p>#UD
If CPUID.01H:ECX.SSE4_2[20] = 0.
If LOCK prefix is used.

### Compatibility Mode Exceptions

Same exceptions as in Protected Mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If the memory address is in a non-canonical form.
<p>#SS(0)
If a memory address referencing the SS segment is in a non-canonical form.
<p>#PF (fault-code)
For a page fault.
<p>#AC(0)
If alignment checking is enabled and an unaligned memory reference is made while the
current privilege level is 3.
<p>#UD
If CPUID.01H:ECX.SSE4_2[20] = 0.
If LOCK prefix is used.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
