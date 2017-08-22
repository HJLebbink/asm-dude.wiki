<b>XTEST</b> —  Test If In Transactional Execution
<table>
	<tr>
		<td><b>Opcode/Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>NP 0F 01 D6 XTEST</td>
		<td>A</td>
		<td>V/V</td>
		<td>HLE or RTM</td>
		<td>Test if executing in a transactional region</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand2</b></td>
		<td><b>Operand3</b></td>
		<td><b>Operand4</b></td>
	</tr>
	<tr>
		<td>A</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
</table>


### Description
The XTEST instruction queries the transactional execution status. If the instruction executes inside a transaction-
ally executing RTM region or a transactionally executing HLE region, then the ZF flag is cleared, else it is set.

### Operation


#### XTEST
```java
IF (RTM_ACTIVE = 1 OR HLE_ACTIVE = 1)
    THEN
        ZF ← 0
    ELSE
        ZF ← 1
FI;
```
### Flags Affected

The ZF flag is cleared if the instruction is executed transactionally; otherwise it is set to 1. The CF, OF, SF, PF, and
AF, flags are cleared.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
XTEST:
int _xtest( void );
```
### SIMD Floating-Point Exceptions

None

### Other Exceptions

<p>#UD
CPUID.(EAX=7, ECX=0):HLE[bit 4] = 0 and CPUID.(EAX=7, ECX=0):RTM[bit 11] = 0.
If LOCK prefix is used.
GETSEC[CAPABILITIES] - Report the SMX Capabilities
<table>
	<tr>
		<td><b>Opcode 0F 37 (EAX = 0) Instruction GETSEC[CAPABILITIES] Report the SMX capabilities. Description The capabilities index is input in EBX with the result returned in EAX.</b></td>
	</tr>
</table>


### Description
The GETSEC[CAPABILITIES] function returns a bit vector of supported GETSEC leaf functions. The CAPABILITIES
leaf of GETSEC is selected with EAX set to 0 at entry. EBX is used as the selector for returning the bit vector field in
EAX. GETSEC[CAPABILITIES] may be executed at all privilege levels, but the CR4.SMXE bit must be set or an unde-
fined opcode exception (\#UD) is returned.

With EBX = 0 upon execution of GETSEC[CAPABILITIES], EAX returns the a bit vector representing status on the
presence of a Intel® TXT-capable chipset and the first 30 available GETSEC leaf functions. The format of the
returned bit vector is provided in Table 6-3.

If bit 0 is set to 1, then an Intel® TXT-capable chipset has been sampled present by the processor. If bits in the
range of 1-30 are set, then the corresponding GETSEC leaf function is available. If the bit value at a given bit index
is 0, then the GETSEC leaf function corresponding to that index is unsupported and attempted execution results in
a \#UD.

Bit 31 of EAX indicates if further leaf indexes are supported. If the Extended Leafs bit 31 is set, then additional leaf
functions are accessed by repeating GETSEC[CAPABILITIES] with EBX incremented by one. When the most signifi-
cant bit of EAX is not set, then additional GETSEC leaf functions are not supported; indexing EBX to a higher value
results in EAX returning zero.

Table 6-3.  Getsec Capability Result Encoding (EBX = 0)
<table>
	<tr>
		<td><b>Field</b></td>
		<td><b>Bit position</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>Chipset Present</td>
		<td>0</td>
		<td>Intel® TXT-capable chipset is present.</td>
	</tr>
	<tr>
		<td>Undefined</td>
		<td>1</td>
		<td>Reserved</td>
	</tr>
	<tr>
		<td>ENTERACCS</td>
		<td>2</td>
		<td>GETSEC[ENTERACCS] is available.</td>
	</tr>
	<tr>
		<td>EXITAC</td>
		<td>3</td>
		<td>GETSEC[EXITAC] is available.</td>
	</tr>
	<tr>
		<td>SENTER</td>
		<td>4</td>
		<td>GETSEC[SENTER] is available.</td>
	</tr>
	<tr>
		<td>SEXIT</td>
		<td>5</td>
		<td>GETSEC[SEXIT] is available.</td>
	</tr>
	<tr>
		<td>PARAMETERS</td>
		<td>6</td>
		<td>GETSEC[PARAMETERS] is available.</td>
	</tr>
	<tr>
		<td>SMCTRL</td>
		<td>7</td>
		<td>GETSEC[SMCTRL] is available.</td>
	</tr>
	<tr>
		<td>WAKEUP</td>
		<td>8</td>
		<td>GETSEC[WAKEUP] is available.</td>
	</tr>
	<tr>
		<td>Undefined</td>
		<td>30:9</td>
		<td>Reserved</td>
	</tr>
	<tr>
		<td>Extended Leafs</td>
		<td>31</td>
		<td>Reserved for extended information reporting of GETSEC capabilities.</td>
	</tr>
</table>

GETSEC[CAPABILITIES] - Report the SMX Capabilities

### Operation

```java
IF (CR4.SMXE=0)
    THEN #UD;
ELSIF (in VMX non-root operation)
    THEN VM Exit (reason=”GETSEC instruction”);
IF (EBX=0) THEN
        BitVector← 0;
        IF (TXT chipset present)
            BitVector[Chipset present]← 1;
        IF (ENTERACCS Available)
            THEN BitVector[ENTERACCS]← 1;
        IF (EXITAC Available)
            THEN BitVector[EXITAC]← 1;
        IF (SENTER Available)
            THEN BitVector[SENTER]← 1;
        IF (SEXIT Available)
            THEN BitVector[SEXIT]← 1;
        IF (PARAMETERS Available)
            THEN BitVector[PARAMETERS]← 1;
        IF (SMCTRL Available)
            THEN BitVector[SMCTRL]← 1;
        IF (WAKEUP Available)
            THEN BitVector[WAKEUP]← 1;
        EAX← BitVector;
ELSE
    EAX← 0;
END;;
```
### Flags Affected
None

Use of Prefixes
LOCK
Causes \#UD
REP\*
Cause \#UD (includes REPNE/REPNZ and REP/REPE/REPZ)
Operand size
Causes \#UD
Segment overrides Ignored
Address size
Ignored
REX
Ignored

### Protected Mode Exceptions

<p>#UD
IF CR4.SMXE = 0.

### Real-Address Mode Exceptions

<p>#UD
IF CR4.SMXE = 0.

### Virtual-8086 Mode Exceptions

<p>#UD
IF CR4.SMXE = 0.

### Compatibility Mode Exceptions

<p>#UD
IF CR4.SMXE = 0.

GETSEC[CAPABILITIES] - Report the SMX Capabilities

### 64-Bit Mode Exceptions
<p>#UD
IF CR4.SMXE = 0.

VM-exit Condition
Reason (GETSEC)
IF in VMX non-root operation.

GETSEC[CAPABILITIES] - Report the SMX Capabilities
GETSEC[ENTERACCS] - Execute Authenticated Chipset Code
<table>
	<tr>
		<td><b>Opcode</b></td>
		<td><b>Instruction</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>0F 37 (EAX = 2)</td>
		<td>GETSEC[ENTERACCS] Enter authenticated code execution mode.</td>
		<td>EBX holds the authenticated code module physical base address. ECX holds the authenticated code module size (bytes).</td>
	</tr>
</table>


### Description
The GETSEC[ENTERACCS] function loads, authenticates and executes an authenticated code module using an
Intel® TXT platform chipset's public key. The ENTERACCS leaf of GETSEC is selected with EAX set to 2 at entry.

There are certain restrictions enforced by the processor for the execution of the GETSEC[ENTERACCS] instruction:

 * Execution is not allowed unless the processor is in protected mode or IA-32e mode with CPL = 0 and
EFLAGS.VM = 0.

 * Processor cache must be available and not disabled, that is, CR0.CD and CR0.NW bits must be 0.

 * For processor packages containing more than one logical processor, CR0.CD is checked to ensure consistency
between enabled logical processors.

 * For enforcing consistency of operation with numeric exception reporting using Interrupt 16, CR0.NE must be
set.

 *  An Intel TXT-capable chipset must be present as communicated to the processor by sampling of the power-on

configuration capability field after reset.

 * The processor can not already be in authenticated code execution mode as launched by a previous
GETSEC[ENTERACCS] or GETSEC[SENTER] instruction without a subsequent exiting using GETSEC[EXITAC]).

 * To avoid potential operability conflicts between modes, the processor is not allowed to execute this instruction
if it currently is in SMM or VMX operation.

 * To insure consistent handling of SIPI messages, the processor executing the GETSEC[ENTERACCS] instruction
must also be designated the BSP (boot-strap processor) as defined by IA32_APIC_BASE.BSP (Bit 8).

Failure to conform to the above conditions results in the processor signaling a general protection exception.

Prior to execution of the ENTERACCS leaf, other logical processors, i.e., RLPs, in the platform must be:

 * Idle in a wait-for-SIPI state (as initiated by an INIT assertion or through reset for non-BSP designated
processors), or

 * In the SENTER sleep state as initiated by a GETSEC[SENTER] from the initiating logical processor (ILP).

If other logical processor(s) in the same package are not idle in one of these states, execution of ENTERACCS
signals a general protection exception. The same requirement and action applies if the other logical processor(s) of
the same package do not have CR0.CD = 0.

A successful execution of ENTERACCS results in the ILP entering an authenticated code execution mode. Prior to
reaching this point, the processor performs several checks. These include:

 * Establish and check the location and size of the specified authenticated code module to be executed by the
processor.

 * Inhibit the ILP’s response to the external events: INIT, A20M, NMI and SMI.

 *  Broadcast a message to enable protection of memory and I/O from other processor agents.

 * Load the designated code module into an authenticated code execution area.

 * Isolate the contents of the authenticated code execution area from further state modification by external
agents.

 *  Authenticate the authenticated code module.

 * Initialize the initiating logical processor state based on information contained in the authenticated code module
header.

 *  Unlock the Intel® TXT-capable chipset private configuration space and TPM locality 3 space.

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code

 *  Begin execution in the authenticated code module at the defined entry point.

The GETSEC[ENTERACCS] function requires two additional input parameters in the general purpose registers EBX
and ECX. EBX holds the authenticated code (AC) module physical base address (the AC module must reside below
4 GBytes in physical address space) and ECX holds the AC module size (in bytes). The physical base address and
size are used to retrieve the code module from system memory and load it into the internal authenticated code
execution area. The base physical address is checked to verify it is on a modulo-4096 byte boundary. The size is
verified to be a multiple of 64, that it does not exceed the internal authenticated code execution area capacity (as
reported by GETSEC[CAPABILITIES]), and that the top address of the AC module does not exceed 32 bits. An error
condition results in an abort of the authenticated code execution launch and the signaling of a general protection
exception.

As an integrity check for proper processor hardware operation, execution of GETSEC[ENTERACCS] will also check
the contents of all the machine check status registers (as reported by the MSRs IA32_MCi_STATUS) for any valid
uncorrectable error condition. In addition, the global machine check status register IA32_MCG_STATUS MCIP bit
must be cleared and the IERR processor package pin (or its equivalent) must not be asserted, indicating that no
machine check exception processing is currently in progress. These checks are performed prior to initiating the
load of the authenticated code module. Any outstanding valid uncorrectable machine check error condition present
in these status registers at this point will result in the processor signaling a general protection violation.

The ILP masks the response to the assertion of the external signals INIT\#, A20M, NMI\#, and SMI\#. This masking
remains active until optionally unmasked by GETSEC[EXITAC] (this defined unmasking behavior assumes
GETSEC[ENTERACCS] was not executed by a prior GETSEC[SENTER]). The purpose of this masking control is to
prevent exposure to existing external event handlers that may not be under the control of the authenticated code
module.

The ILP sets an internal flag to indicate it has entered authenticated code execution mode. The state of the A20M
pin is likewise masked and forced internally to a de-asserted state so that any external assertion is not recognized
during authenticated code execution mode.

To prevent other (logical) processors from interfering with the ILP operating in authenticated code execution mode,
memory (excluding implicit write-back transactions) access and I/O originating from other processor agents are
blocked. This protection starts when the ILP enters into authenticated code execution mode. Only memory and I/O
transactions initiated from the ILP are allowed to proceed. Exiting authenticated code execution mode is done by
executing GETSEC[EXITAC]. The protection of memory and I/O activities remains in effect until the ILP executes
GETSEC[EXITAC].

Prior to launching the authenticated execution module using GETSEC[ENTERACCS] or GETSEC[SENTER], the
processor’s MTRRs (Memory Type Range Registers) must first be initialized to map out the authenticated RAM
addresses as WB (writeback). Failure to do so may affect the ability for the processor to maintain isolation of the
loaded authenticated code module. If the processor detected this requirement is not met, it will signal an Intel®
TXT reset condition with an error code during the loading of the authenticated code module.

While physical addresses within the load module must be mapped as WB, the memory type for locations outside of
the module boundaries must be mapped to one of the supported memory types as returned by GETSEC[PARAME-
TERS] (or UC as default).

To conform to the minimum granularity of MTRR MSRs for specifying the memory type, authenticated code RAM
(ACRAM) is allocated to the processor in 4096 byte granular blocks. If an AC module size as specified in ECX is not
a multiple of 4096 then the processor will allocate up to the next 4096 byte boundary for mapping as ACRAM with
indeterminate data. This pad area will not be visible to the authenticated code module as external memory nor can
it depend on the value of the data used to fill the pad area.

At the successful completion of GETSEC[ENTERACCS], the architectural state of the processor is partially initialized
from contents held in the header of the authenticated code module. The processor GDTR, CS, and DS selectors are
initialized from fields within the authenticated code module. Since the authenticated code module must be relocat-
able, all address references must be relative to the authenticated code module base address in EBX. The processor
GDTR base value is initialized to the AC module header field GDTBasePtr + module base address held in EBX and
the GDTR limit is set to the value in the GDTLimit field. The CS selector is initialized to the AC module header
SegSel field, while the DS selector is initialized to CS + 8. The segment descriptor fields are implicitly initialized to
BASE=0, LIMIT=FFFFFh, G=1, D=1, P=1, S=1, read/write access for DS, and execute/read access for CS. The
processor begins the authenticated code module execution with the EIP set to the AC module header EntryPoint
field + module base address (EBX). The AC module based fields used for initializing the processor state are checked
for consistency and any failure results in a shutdown condition.

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code
A summary of the register state initialization after successful completion of GETSEC[ENTERACCS] is given for the
processor in Table 6-4. The paging is disabled upon entry into authenticated code execution mode. The authenti-
cated code module is loaded and initially executed using physical addresses. It is up to the system software after
execution of GETSEC[ENTERACCS] to establish a new (or restore its previous) paging environment with an appro-
priate mapping to meet new protection requirements. EBP is initialized to the authenticated code module base
physical address for initial execution in the authenticated environment. As a result, the authenticated code can
reference EBP for relative address based references, given that the authenticated code module must be position
independent.

Table 6-4.  Register State Initialization after GETSEC[ENTERACCS]
<table>
	<tr>
		<td><b>Register State</b></td>
		<td><b>Initialization Status</b></td>
		<td><b>Comment</b></td>
	</tr>
	<tr>
		<td>CR0 CR4 EFLAGS IA32_EFER EIP [E|R]BX ECX [E|R]DX EBP CS DS GDTR DR7 IA32_DEBUGCTL IA32_MISC_ENABLE</td>
		<td>PG←0, AM←0, WP←0: Others unchanged MCE←0: Others unchanged 00000002H 0H AC.base + EntryPoint Pre-ENTERACCS state: Next [E|R]IP prior to GETSEC[ENTERACCS] Pre-ENTERACCS state: [31:16]=GDTR.limit; [15:0]=CS.sel Pre-ENTERACCS state: GDTR base AC.base Sel=[SegSel], base=0, limit=FFFFFh, G=1, D=1, AR=9BH Sel=[SegSel] +8, base=0, limit=FFFFFh, G=1, D=1, AR=93H Base= AC.base (EBX) + [GDTBasePtr], Limit=[GDTLimit] 00000400H 0H See Table 6-5 for example.</td>
		<td>Paging, Alignment Check, Write-protection are disabled. Machine Check Exceptions disabled. IA-32e mode disabled. AC.base is in EBX as input to GETSEC[ENTERACCS]. Carry forward 64-bit processor state across GETSEC[ENTERACCS]. Carry forward processor state across GETSEC[ENTERACCS]. Carry forward 64-bit processor state across GETSEC[ENTERACCS]. The number of initialized fields may change due to processor implementation.</td>
	</tr>
</table>

The segmentation related processor state that has not been initialized by GETSEC[ENTERACCS] requires appro-
priate initialization before use. Since a new GDT context has been established, the previous state of the segment
selector values held in ES, SS, FS, GS, TR, and LDTR might not be valid.

The MSR IA32_EFER is also unconditionally cleared as part of the processor state initialized by ENTERACCS. Since
paging is disabled upon entering authenticated code execution mode, a new paging environment will have to be
reestablished in order to establish IA-32e mode while operating in authenticated code execution mode.

Debug exception and trap related signaling is also disabled as part of GETSEC[ENTERACCS]. This is achieved by
resetting DR7, TF in EFLAGs, and the MSR IA32_DEBUGCTL. These debug functions are free to be re-enabled once
supporting exception handler(s), descriptor tables, and debug registers have been properly initialized following

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code
entry into authenticated code execution mode. Also, any pending single-step trap condition will have been cleared
upon entry into this mode.

The IA32_MISC_ENABLE MSR is initialized upon entry into authenticated execution mode. Certain bits of this MSR
are preserved because preserving these bits may be important to maintain previously established platform settings
(See the footnote for Table 6-5.). The remaining bits are cleared for the purpose of establishing a more consistent
environment for the execution of authenticated code modules. One of the impacts of initializing this MSR is any
previous condition established by the MONITOR instruction will be cleared.

To support the possible return to the processor architectural state prior to execution of GETSEC[ENTERACCS],
certain critical processor state is captured and stored in the general- purpose registers at instruction completion.
[E|R]BX holds effective address ([E|R]IP) of the instruction that would execute next after GETSEC[ENTERACCS],
ECX[15:0] holds the CS selector value, ECX[31:16] holds the GDTR limit field, and [E|R]DX holds the GDTR base
field. The subsequent authenticated code can preserve the contents of these registers so that this state can be
manually restored if needed, prior to exiting authenticated code execution mode with GETSEC[EXITAC]. For the
processor state after exiting authenticated code execution mode, see the description of GETSEC[SEXIT].

Table 6-5.  IA32_MISC_ENABLE MSR Initialization1 by ENTERACCS and SENTER
<table>
	<tr>
		<td><b>Field</b></td>
		<td><b>Bit position</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>Fast strings enable</td>
		<td>0</td>
		<td>Clear to 0.</td>
	</tr>
	<tr>
		<td>FOPCODE compatibility mode enable</td>
		<td>2</td>
		<td>Clear to 0.</td>
	</tr>
	<tr>
		<td>Thermal monitor enable</td>
		<td>3</td>
		<td>Set to 1 if other thermal monitor capability is not enabled.2</td>
	</tr>
	<tr>
		<td>Split-lock disable</td>
		<td>4</td>
		<td>Clear to 0.</td>
	</tr>
	<tr>
		<td>Bus lock on cache line splits disable</td>
		<td>8</td>
		<td>Clear to 0.</td>
	</tr>
	<tr>
		<td>Hardware prefetch disable</td>
		<td>9</td>
		<td>Clear to 0.</td>
	</tr>
	<tr>
		<td>GV1/2 legacy enable</td>
		<td>15</td>
		<td>Clear to 0.</td>
	</tr>
	<tr>
		<td>MONITOR/MWAIT s/m enable</td>
		<td>18</td>
		<td>Clear to 0.</td>
	</tr>
	<tr>
		<td>Adjacent sector prefetch disable</td>
		<td>19</td>
		<td>Clear to 0.</td>
	</tr>
</table>

NOTES:
1. The number of IA32_MISC_ENABLE fields that are initialized may vary due to processor implementations.
2. ENTERACCS (and SENTER) initialize the state of processor thermal throttling such that at least a minimum level is enabled. If thermal
throttling is already enabled when executing one of these GETSEC leaves, then no change in the thermal throttling control settings
will occur. If thermal throttling is disabled, then it will be enabled via setting of the thermal throttle control bit 3 as a result of execut-
ing these GETSEC leaves.
The IDTR will also require reloading with a new IDT context after entering authenticated code execution mode,
before any exceptions or the external interrupts INTR and NMI can be handled. Since external interrupts are re-
enabled at the completion of authenticated code execution mode (as terminated with EXITAC), it is recommended
that a new IDT context be established before this point. Until such a new IDT context is established, the
programmer must take care in not executing an INT n instruction or any other operation that would result in an
exception or trap signaling.

Prior to completion of the GETSEC[ENTERACCS] instruction and after successful authentication of the AC module,
the private configuration space of the Intel TXT chipset is unlocked. The authenticated code module alone can gain
access to this normally restricted chipset state for the purpose of securing the platform.

Once the authenticated code module is launched at the completion of GETSEC[ENTERACCS], it is free to enable
interrupts by setting EFLAGS.IF and enable NMI by execution of IRET. This presumes that it has re-established
interrupt handling support through initialization of the IDT, GDT, and corresponding interrupt handling code.

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code
Operation in a Uni-Processor Platform
(\* The state of the internal flag ACMODEFLAG persists across instruction boundary \*)
IF (CR4.SMXE=0)
THEN \#UD;
ELSIF (in VMX non-root operation)
THEN VM Exit (reason=”GETSEC instruction”);
ELSIF (GETSEC leaf unsupported)
THEN \#UD;
ELSIF ((in VMX operation) or
(CR0.PE=0) or (CR0.CD=1) or (CR0.NW=1) or (CR0.NE=0) or
(CPL>0) or (EFLAGS.VM=1) or
(IA32_APIC_BASE.BSP=0) or
(TXT chipset not present) or
(ACMODEFLAG=1) or (IN_SMM=1))
THEN \#GP(0);
IF (GETSEC[PARAMETERS].Parameter_Type = 5, MCA_Handling (bit 6) = 0)
FOR I = 0 to IA32_MCG_CAP.COUNT-1 DO
IF (IA32_MC[I]_STATUS = uncorrectable error)
THEN \#GP(0);
OD;
FI;
IF (IA32_MCG_STATUS.MCIP=1) or (IERR pin is asserted)
THEN \#GP(0);
ACBASE← EBX;
ACSIZE← ECX;
IF (((ACBASE MOD 4096) ≠ 0) or ((ACSIZE MOD 64 ) ≠ 0 ) or (ACSIZE < minimum module size) OR (ACSIZE > authenticated RAM
capacity)) or ((ACBASE+ACSIZE) > (2^32 -1)))
THEN \#GP(0);
IF (secondary thread(s) CR0.CD = 1) or ((secondary thread(s) NOT(wait-for-SIPI)) and
(secondary thread(s) not in SENTER sleep state)
THEN \#GP(0);
Mask SMI, INIT, A20M, and NMI external pin events;
IA32_MISC_ENABLE← (IA32_MISC_ENABLE & MASK_CONST\*)
(\* The hexadecimal value of MASK_CONST may vary due to processor implementations \*)
A20M← 0;
IA32_DEBUGCTL← 0;
Invalidate processor TLB(s);
Drain Outgoing Transactions;
ACMODEFLAG← 1;
SignalTXTMessage(ProcessorHold);
Load the internal ACRAM based on the AC module size;
(\* Ensure that all ACRAM loads hit Write Back memory space \*)
IF (ACRAM memory type ≠ WB)
THEN TXT-SHUTDOWN(\#BadACMMType);
IF (AC module header version isnot supported) OR (ACRAM[ModuleType] ≠ 2)
THEN TXT-SHUTDOWN(\#UnsupportedACM);
(\* Authenticate the AC Module and shutdown with an error if it fails \*)
KEY← GETKEY(ACRAM, ACBASE);
KEYHASH← HASH(KEY);
CSKEYHASH← READ(TXT.PUBLIC.KEY);
IF (KEYHASH ≠ CSKEYHASH)
THEN TXT-SHUTDOWN(\#AuthenticateFail);
SIGNATURE← DECRYPT(ACRAM, ACBASE, KEY);
(\* The value of SIGNATURE_LEN_CONST is implementation-specific\*)

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code
FOR I=0 to SIGNATURE_LEN_CONST - 1 DO
ACRAM[SCRATCH.I]← SIGNATURE[I];
COMPUTEDSIGNATURE← HASH(ACRAM, ACBASE, ACSIZE);
FOR I=0 to SIGNATURE_LEN_CONST - 1 DO
ACRAM[SCRATCH.SIGNATURE_LEN_CONST+I]← COMPUTEDSIGNATURE[I];
IF (SIGNATURE ≠ COMPUTEDSIGNATURE)
THEN TXT-SHUTDOWN(\#AuthenticateFail);
ACMCONTROL← ACRAM[CodeControl];
IF ((ACMCONTROL.0 = 0) and (ACMCONTROL.1 = 1) and (snoop hit to modified line detected on ACRAM load))
THEN TXT-SHUTDOWN(\#UnexpectedHITM);
IF (ACMCONTROL reserved bits are set)
THEN TXT-SHUTDOWN(\#BadACMFormat);
IF ((ACRAM[GDTBasePtr] < (ACRAM[HeaderLen] \* 4 + Scratch_size)) OR
((ACRAM[GDTBasePtr] + ACRAM[GDTLimit]) >= ACSIZE))
THEN TXT-SHUTDOWN(\#BadACMFormat);
IF ((ACMCONTROL.0 = 1) and (ACMCONTROL.1 = 1) and (snoop hit to modified line detected on ACRAM load))
THEN ACEntryPoint← ACBASE+ACRAM[ErrorEntryPoint];
ELSE
ACEntryPoint← ACBASE+ACRAM[EntryPoint];
IF ((ACEntryPoint >= ACSIZE) OR (ACEntryPoint < (ACRAM[HeaderLen] \* 4 + Scratch_size)))THEN TXT-SHUTDOWN(\#BadACMFormat);
IF (ACRAM[GDTLimit] & FFFF0000h)
THEN TXT-SHUTDOWN(\#BadACMFormat);
IF ((ACRAM[SegSel] > (ACRAM[GDTLimit] - 15)) OR (ACRAM[SegSel] < 8))
THEN TXT-SHUTDOWN(\#BadACMFormat);
IF ((ACRAM[SegSel].TI=1) OR (ACRAM[SegSel].RPL≠0))
THEN TXT-SHUTDOWN(\#BadACMFormat);
CR0.[PG.AM.WP]← 0;
CR4.MCE← 0;
EFLAGS← 00000002h;
IA32_EFER← 0h;
[E|R]BX← [E|R]IP of the instruction after GETSEC[ENTERACCS];
ECX← Pre-GETSEC[ENTERACCS] GDT.limit:CS.sel;
[E|R]DX← Pre-GETSEC[ENTERACCS] GDT.base;
EBP← ACBASE;
GDTR.BASE← ACBASE+ACRAM[GDTBasePtr];
GDTR.LIMIT← ACRAM[GDTLimit];
CS.SEL← ACRAM[SegSel];
CS.BASE← 0;
CS.LIMIT← FFFFFh;
CS.G← 1;
CS.D← 1;
CS.AR← 9Bh;
DS.SEL← ACRAM[SegSel]+8;
DS.BASE← 0;
DS.LIMIT← FFFFFh;
DS.G← 1;
DS.D← 1;
DS.AR← 93h;
DR7← 00000400h;
IA32_DEBUGCTL← 0;
SignalTXTMsg(OpenPrivate);
SignalTXTMsg(OpenLocality3);
EIP← ACEntryPoint;
END;

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code

### Flags Affected
All flags are cleared.

Use of Prefixes
LOCK
Causes \#UD.
REP\*
Cause \#UD (includes REPNE/REPNZ and REP/REPE/REPZ).
Operand size
Causes \#UD.
Segment overrides Ignored.
Address size
Ignored.
REX
Ignored.

### Protected Mode Exceptions

<p>#UD
If CR4.SMXE = 0.
If GETSEC[ENTERACCS] is not reported as supported by GETSEC[CAPABILITIES].
<p>#GP(0)
If CR0.CD = 1 or CR0.NW = 1 or CR0.NE = 0 or CR0.PE = 0 or CPL > 0 or EFLAGS.VM = 1.
If a Intel® TXT-capable chipset is not present.
If in VMX root operation.
If the initiating processor is not designated as the bootstrap processor via the MSR bit
IA32_APIC_BASE.BSP.
If the processor is already in authenticated code execution mode.
If the processor is in SMM.
If a valid uncorrectable machine check error is logged in IA32_MC[I]_STATUS.
If the authenticated code base is not on a 4096 byte boundary.
If the authenticated code size > processor internal authenticated code area capacity.
If the authenticated code size is not modulo 64.
If other enabled logical processor(s) of the same package CR0.CD = 1.
If other enabled logical processor(s) of the same package are not in the wait-for-SIPI or
SENTER sleep state.

### Real-Address Mode Exceptions

<p>#UD
If CR4.SMXE = 0.
If GETSEC[ENTERACCS] is not reported as supported by GETSEC[CAPABILITIES].
<p>#GP(0)
GETSEC[ENTERACCS] is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
If CR4.SMXE = 0.
If GETSEC[ENTERACCS] is not reported as supported by GETSEC[CAPABILITIES].
<p>#GP(0)
GETSEC[ENTERACCS] is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

All protected mode exceptions apply.
<p>#GP
IF AC code module does not reside in physical address below 2^32 -1.

### 64-Bit Mode Exceptions

All protected mode exceptions apply.
<p>#GP
IF AC code module does not reside in physical address below 2^32 -1.

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code
VM-exit Condition
Reason (GETSEC)
IF in VMX non-root operation.

GETSEC[ENTERACCS] - Execute Authenticated Chipset Code

 --- 
<p align="right"><i>Source: Intel® Architecture Software Developer's Manual (JULY 2017)<br>Generated: 22-aug-2017: 11:37:19</i></p>
