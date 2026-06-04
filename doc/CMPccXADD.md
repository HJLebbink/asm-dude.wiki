<b>CMPccXADD</b> — Compare and Add if Condition is Met
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E6 !(11):rrr:bbb CMPBEXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If below or equal (CF=1 or ZF=1), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E6 !(11):rrr:bbb CMPBEXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If below or equal (CF=1 or ZF=1), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E2 !(11):rrr:bbb CMPBXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If below (CF=1), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E2 !(11):rrr:bbb CMPBXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If below (CF=1), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 EE !(11):rrr:bbb CMPLEXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If less or equal (ZF=1 or SF≠OF), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 EE !(11):rrr:bbb CMPLEXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If less or equal (ZF=1 or SF≠OF), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 EC !(11):rrr:bbb CMPLXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If less (SF≠OF), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 EC !(11):rrr:bbb CMPLXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If less (SF≠OF), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E7 !(11):rrr:bbb CMPNBEXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not below or equal (CF=0 and ZF=0), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
</table>

<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E7 !(11):rrr:bbb CMPNBEXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not below or equal (CF=0 and ZF=0), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E3 !(11):rrr:bbb CMPNBXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not below (CF=0), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E3 !(11):rrr:bbb CMPNBXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not below (CF=0), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 EF !(11):rrr:bbb CMPNLEXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not less or equal (ZF=0 and SF=OF), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 EF !(11):rrr:bbb CMPNLEXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not less or equal (ZF=0 and SF=OF), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 ED !(11):rrr:bbb CMPNLXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not less (SF=OF), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 ED !(11):rrr:bbb CMPNLXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not less (SF=OF), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E1 !(11):rrr:bbb CMPNOXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not overflow (OF=0), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E1 !(11):rrr:bbb CMPNOXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not overflow (OF=0), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
</table>

<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 EB !(11):rrr:bbb CMPNPXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not parity (PF=0), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 EB !(11):rrr:bbb CMPNPXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not parity (PF=0), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E9 !(11):rrr:bbb CMPNSXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not sign (SF=0), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E9 !(11):rrr:bbb CMPNSXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not sign (SF=0), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E5 !(11):rrr:bbb CMPNZXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If not zero (ZF=0), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E5 !(11):rrr:bbb CMPNZXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If not zero (ZF=0), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E0 !(11):rrr:bbb CMPOXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If overflow (OF=1), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E0 !(11):rrr:bbb CMPOXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If overflow (OF=1), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 EA !(11):rrr:bbb CMPPXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If parity (PF=1), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 EA !(11):rrr:bbb CMPPXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If parity (PF=1), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
</table>

<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E8 !(11):rrr:bbb CMPSXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If sign (SF=1), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E8 !(11):rrr:bbb CMPSXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If sign (SF=1), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 E4 !(11):rrr:bbb CMPZXADD m32, r32, r32</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r32 (second operand) with value in m32. If zero (ZF=1), add value from r32 (third operand) to m32 and write new value in m32. The second operand is always updated with the original value from m32.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W1 E4 !(11):rrr:bbb CMPZXADD m64, r64, r64</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>CMPCCXADD</td>
		<td>Compare value in r64 (second operand) with value in m64. If zero (ZF=1), add value from r64 (third operand) to m64 and write new value in m64. The second operand is always updated with the original value from m64.</td>
	</tr>
</table>

1

### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Tuple Type</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>A</td>
		<td>N/A</td>
		<td>ModRM:r/m (r, w)</td>
		<td>ModRM:reg (r, w)</td>
		<td>VEX.vvvv (r)</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction compares the value from memory with the value of the second operand. If the specified condition
is met, then the processor will add the third operand to the memory operand and write it into memory, else the
memory is unchanged by this instruction.

This instruction must have MODRM.MOD equal to 0, 1, or 2. The value 3 for MODRM.MOD is reserved and will cause
an invalid opcode exception (\#UD).

The second operand is always updated with the original value of the memory operand. The EFLAGS conditions are
updated from the results of the comparison.The instruction uses an implicit lock. This instruction does not permit
the use of an explicit lock prefix.

### Operation


#### CMPCCXADD srcdest1, srcdest2, src3

```java
tmp1 ← load lock srcdest1
tmp2 ← tmp1 + src3
EFLAGS.CS,OF,SF,ZF,AF,PF ← CMP tmp1, srcdest2
IF <condition>:
    srcdest1 ← store unlock tmp2
ELSE
    srcdest1 ← store unlock tmp1
srcdest2 ←tmp1
1. ModRM.MOD != 011B
```

### Flags Affected

The EFLAGS conditions are updated from the results of the comparison.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
CMPCCXADD int _cmpccxadd_epi32 (void* __A, int __B, int __C, const int __D);
CMPCCXADD __int64 _cmpccxadd_epi64 (void* __A, __int64 __B, __int64 __C, const int __D);
```
### SIMD Floating-Point Exceptions

None.

### Exceptions

Exceptions Type 14; see Table 2-31.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
