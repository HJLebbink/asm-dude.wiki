<b>UIRET</b> — User-Interrupt Return
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 0F 01 EC UIRET</td>
		<td>ZO</td>
		<td>V/I</td>
		<td>UINTR</td>
		<td>Return from handling a user interrupt.</td>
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
		<td>ZO</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

UIRET returns from the handling of a user interrupt. It can be executed regardless of CPL.

Execution of UIRET inside a transactional region causes a transactional abort; the abort loads EAX as it would have
had it been due to an execution of IRET.

UIRET can be tracked by Architectural Last Branch Records (LBRs), Intel Processor Trace (Intel PT), and Performance Monitoring. For both Intel PT and LBRs, UIRET is recorded in precisely the same manner as IRET. Hence for
LBRs, UIRETs fall into the OTHER_BRANCH category, which implies that IA32_LBR_CTL.OTHER_BRANCH[bit 22]
must be set to record user-interrupt delivery, and that the IA32_LBR_x_INFO.BR_TYPE field will indicate
OTHER_BRANCH for any recorded user interrupt. For Intel PT, control flow tracing must be enabled by setting
IA32_RTIT_CTL.BranchEn[bit 13].

UIRET will also increment performance counters for which counting BR_INST_RETIRED.FAR_BRANCH is enabled.

### Operation

```java
    Pop tempRIP;
    Pop tempRFLAGS; // see below for how this is used to load RFLAGS
    Pop tempRSP;
    IF tempRIP is not canonical in current paging mode
        THEN #GP(0);
    FI;
    IF ShadowStackEnabled(CPL)
        THEN
            PopShadowStack SSRIP;
            IF SSRIP ≠ tempRIP
                THEN #CP (FAR-RET/IRET);
            FI;
    FI;
    RIP ← tempRIP;
    // update in RFLAGS only CF, PF, AF, ZF, SF, TF, DF, OF, NT, RF, AC, and ID
    RFLAGS ← (RFLAGS & ~254DD5H) | (tempRFLAGS & 254DD5H);
    RSP ← tempRSP;
    IF CPUID.07H.01H:EDX.UIRET_UIF[17] = 1
        THEN UIF ← tempRFLAGS[1];
        ELSE UIF ← 1;
    FI;
    Clear any cache-line monitoring established by MONITOR or UMONITOR;
```
### Flags Affected

See the Operation section.

### Protected Mode Exceptions

<p>#UD
The UIRET instruction is not recognized in protected mode.

### Real-Address Mode Exceptions

<p>#UD
The UIRET instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The UIRET instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
The UIRET instruction is not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If the return instruction pointer is non-canonical.
<p>#SS(0)
If an attempt to pop a value off the stack causes a non-canonical address to be referenced.
<p>#PF(fault-code)
If a page fault occurs.
<p>#AC(0)
If alignment checking is enabled and an unaligned memory reference is made while the
current privilege level is 3.
<p>#CP
If return instruction pointer from stack and shadow stack do not match.
<p>#UD
If the LOCK prefix is used.
If executed inside an enclave.
If CR4.UINTR = 0.
If CPUID.07H.00H:EDX.UINTR[5] = 0.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
