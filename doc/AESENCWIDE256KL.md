<b>AESENCWIDE256KL</b> — Perform 14 Rounds of AES Encryption Flow with Key Locker on 8 Blocks
Using 256-Bit Key
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32-bit Mode</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 0F 38 D8 !(11):010:bbb AESENCWIDE256KL m512, <XMM0-7></td>
		<td>A</td>
		<td>V/V</td>
		<td>AES_WIDE</td>
		<td>Encrypt XMM0-7 using 256-bit AES key indicated by handle at m512 and store each resultant block back to its corresponding register.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Tuple</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operands 2—9</b></td>
	</tr>
	<tr>
		<td>A</td>
		<td>N/A</td>
		<td>ModRM:r/m (r)</td>
		<td>Implicit XMM0-7 (r, w)</td>
	</tr>
</table>


### Description
1
The AESENCWIDE256KL instruction performs 14 rounds of AES to encrypt each of the eight blocks in XMM0-7
using the 256-bit key indicated by the handle from the second operand. It replaces each input block in XMM0-7
with its corresponding encrypted block if the operation succeeds (e.g., does not run into a handle violation failure).

### Operation


#### AESENCWIDE256KL

```java
Handle ← UnalignedLoad of 512 bit (SRC);
                            // Load is not guaranteed to be atomic.
Illegal Handle = (
                HandleReservedBitSet (Handle) ||
                (Handle[0] AND (CPL > 0)) ||
                Handle [1] ||
                HandleKeyType (Handle) != HANDLE_KEY_TYPE_AES256
                );
IF (Illegal Handle)
    THEN RFLAGS.ZF ← 1;
    ELSE
        (UnwrappedKey, Authentic) ← UnwrapKeyAndAuthenticate512 (Handle[511:0], IWKey);
        IF (Authentic == 0)
            THEN RFLAGS.ZF ← 1;
            ELSE
                XMM0 ← AES256Encrypt (XMM0, UnwrappedKey) ;
                XMM1 ← AES256Encrypt (XMM1, UnwrappedKey) ;
                XMM2 ← AES256Encrypt (XMM2, UnwrappedKey) ;
                XMM3 ← AES256Encrypt (XMM3, UnwrappedKey) ;
                XMM4 ← AES256Encrypt (XMM4, UnwrappedKey) ;
                XMM5 ← AES256Encrypt (XMM5, UnwrappedKey) ;
                XMM6 ← AES256Encrypt (XMM6, UnwrappedKey) ;
                XMM7 ← AES256Encrypt (XMM7, UnwrappedKey) ;
                RFLAGS.ZF ← 0;
        FI;
FI;
RFLAGS.OF, SF, AF, PF, CF ← 0;
1. Further details on Key Locker and usage of this instruction can be found here:
    https://software.intel.com/content/www/us/en/develop/download/intel-key-locker-specification.html.
```

### Flags Affected

ZF is set to 0 if the operation succeeded and set to 1 if the operation failed due to a handle violation. The other
arithmetic flags (OF, SF, AF, PF, CF) are cleared to 0.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
AESENCWIDE256KLunsigned char _mm_aesencwide256kl_u8(__m128i odata[8], const __m128i idata[8], const void* h);
```
### Exceptions (All Operating Modes)

<p>#UD
If the LOCK prefix is used.
If CPUID.07H.00H:ECX.KEY_LOCKER[23] = 0.
If CR4.KL = 0.
If CPUID.19H:EBX.AESKLE[0] = 0.
If CR0.EM = 1.
If CR4.OSFXSR = 0.
If CPUID.19H:EBX.AES_WIDE[2] = 0.
<p>#NM
If CR0.TS = 1.
<p>#PF
If a page fault occurs.
<p>#GP(0)
If a memory operand effective address is outside the CS, DS, ES, FS, or GS segment limit.
If the DS, ES, FS, or GS register is used to access memory and it contains a NULL segment
selector.
If the memory address is in a non-canonical form.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
If a memory address referencing the SS segment is in a non-canonical form.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
