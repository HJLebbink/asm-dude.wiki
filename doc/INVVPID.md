VMX INSTRUCTION REFERENCE
<b>INVVPID</b> — Invalidate Translations Based on VPID
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/En</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>66 0F 38 81 INVVPID r64, m128</td>
		<td>RM</td>
		<td>Invalidates entries in the TLBs and paging-structure caches based on VPID (in 64-bit mode).</td>
	</tr>
	<tr>
		<td>66 0F 38 81 INVVPID r32, m128</td>
		<td>RM</td>
		<td>Invalidates entries in the TLBs and paging-structure caches based on VPID (outside 64-bit mode).</td>
	</tr>
</table>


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
		<td>ModRM:reg (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
</table>


### Description

Invalidates mappings in the translation lookaside buffers (TLBs) and paging-structure caches based on virtual-processor identifier (VPID). (See Chapter 31, “VMX Support for Address Translation.”) Invalidation is based on
the INVVPID type specified in the register operand and the INVVPID descriptor specified in the memory
operand.

Outside IA-32e mode, the register operand is always 32 bits, regardless of the value of CS.D; in 64-bit mode, the
register operand has 64 bits (the instruction cannot be executed in compatibility mode).

The INVVPID types supported by a logical processors are reported in the IA32_VMX_EPT_VPID_CAP MSR (see
Appendix A, “VMX Capability Reporting Facility”). There are four INVVPID types currently defined:

 * Individual-address invalidation: If the INVVPID type is 0, the logical processor invalidates mappings for the
linear address and VPID specified in the INVVPID descriptor. In some cases, it may invalidate mappings for
other linear addresses (or other VPIDs) as well.

 * Single-context invalidation: If the INVVPID type is 1, the logical processor invalidates all mappings tagged with
the VPID specified in the INVVPID descriptor. In some cases, it may invalidate mappings for other VPIDs as
well.

 * All-contexts invalidation: If the INVVPID type is 2, the logical processor invalidates all mappings tagged with all
VPIDs except VPID 0000H. In some cases, it may invalidate translations with VPID 0000H as well.

 * Single-context invalidation, retaining global translations: If the INVVPID type is 3, the logical processor
invalidates all mappings tagged with the VPID specified in the INVVPID descriptor except global translations. In
some cases, it may invalidate global translations (and mappings with other VPIDs) as well. See the “Caching
®
Translation Information” section in Chapter 5 of the Intel 64 and IA-32 Architectures Software Developer’s
Manual, Volume 3A, for information about global translations.

If an unsupported INVVPID type is specified, the instruction fails.

INVVPID invalidates all the specified mappings for the indicated VPID(s) regardless of the EPTP and PCID values
with which those mappings may be associated.

The INVVPID descriptor comprises 128 bits and consists of a VPID and a linear address as shown in Figure 33-2.
<table>
	<tr>
		<td><b>127 64 63 16 15 0 Linear Address Reserved (must be zero) VPID</b></td>
	</tr>
</table>

Figure 33-2.  INVVPID Descriptor

33-6 Vol. 3C
VMX INSTRUCTION REFERENCE

### Operation

```java
IF (not in VMX operation) or (CR0.PE = 0) or (RFLAGS.VM = 1) or (IA32_EFER.LMA = 1 and CS.L = 0)
    THEN #UD;
ELSIF in VMX non-root operation
    THEN VM exit;
ELSIF CPL > 0
    THEN #GP(0);
    ELSE
        INVVPID_TYPE ← value of register operand;
        IF IA32_VMX_EPT_VPID_CAP MSR indicates that processor does not support
        INVVPID_TYPE
            THEN VMfail(Invalid operand to INVEPT/INVVPID);
            ELSE
                        // INVVPID_TYPE must be in the range 0–3
                INVVPID_DESC ← value of memory operand;
                IF INVVPID_DESC[63:16] ≠ 0
                    THEN VMfail(Invalid operand to INVEPT/INVVPID);
                    ELSE
                        CASE INVVPID_TYPE OF
                            0:
                            // individual-address invalidation
                            VPID ← INVVPID_DESC[15:0];
                            IF VPID = 0
                            THEN VMfail(Invalid operand to INVEPT/INVVPID);
                            ELSE
                            GL_ADDR ← INVVPID_DESC[127:64];
                            IF (GL_ADDR is not in a canonical form)
                            THEN
                            VMfail(Invalid operand to INVEPT/INVVPID);
                            ELSE
                            Invalidate mappings for GL_ADDR tagged with VPID;
                            VMsucceed;
                            FI;
                            FI;
                            BREAK;
                            1:
                            // single-context invalidation
                            VPID ← INVVPID_DESC[15:0];
                            IF VPID = 0
                            THEN VMfail(Invalid operand to INVEPT/INVVPID);
                            ELSE
                            Invalidate all mappings tagged with VPID;
                            VMsucceed;
                            FI;
                            BREAK;
                            2:
                            // all-context invalidation
                            Invalidate all mappings tagged with all non-zero VPIDs;
                            VMsucceed;
                            BREAK;
                            3:
                            // single-context invalidation retaining globals
                            VPID ← INVVPID_DESC[15:0];
                            IF VPID = 0
                            THEN VMfail(Invalid operand to INVEPT/INVVPID);
                            ELSE
                            Invalidate all mappings tagged with VPID except global translations;
                            VMsucceed;
                            33-7 Vol. 3C
```
```java
VMX INSTRUCTION REFERENCE
                            FI;
                            BREAK;
                        ESAC;
                FI;
        FI;
FI;
```
### Flags Affected

See the operation section and Section 33.2.

### Protected Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
If the memory operand effective address is outside the CS, DS, ES, FS, or GS segment limit.
If the DS, ES, FS, or GS register contains an unusable segment.
If the source operand is located in an execute-only code segment.
<p>#PF(fault-code)
If a page fault occurs in accessing the memory operand.
<p>#SS(0)
If the memory operand effective address is outside the SS segment limit.
If the SS register contains an unusable segment.
<p>#UD
If not in VMX operation.
If the logical processor does not support VPIDs (IA32_VMX_PROCBASED_CTLS2[37]=0).
If the logical processor supports VPIDs (IA32_VMX_PROCBASED_CTLS2[37]=1) but does not
support the INVVPID instruction (IA32_VMX_EPT_VPID_CAP[32]=0).

### Real-Address Mode Exceptions

<p>#UD
The INVVPID instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The INVVPID instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
The INVVPID instruction is not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
If the memory operand is in the CS, DS, ES, FS, or GS segments and the memory address is
in a non-canonical form.
<p>#PF(fault-code)
If a page fault occurs in accessing the memory operand.
<p>#SS(0)
If the memory destination operand is in the SS segment and the memory address is in a non-canonical form.
<p>#UD
If not in VMX operation.
If the logical processor does not support VPIDs (IA32_VMX_PROCBASED_CTLS2[37]=0).
If the logical processor supports VPIDs (IA32_VMX_PROCBASED_CTLS2[37]=1) but does not
support the INVVPID instruction (IA32_VMX_EPT_VPID_CAP[32]=0).

33-8 Vol. 3C

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
