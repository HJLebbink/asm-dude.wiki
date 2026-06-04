INTEL® SGX INSTRUCTION REFERENCES
<b>EDECCSSA</b> — Decrements TCS.CSSA
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EAX = 09H ENCLU[EDECCSSA]</td>
		<td>IR</td>
		<td>V/V</td>
		<td>EDECCSSA</td>
		<td>This leaf function decrements TCS.CSSA.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>EAX</b></td>
	</tr>
	<tr>
		<td>IR</td>
		<td>EDECCSSA (In)</td>
	</tr>
</table>


### Description

This leaf function changes the current SSA frame by decrementing TCS.CSSA for the current enclave thread. If the
enclave has enabled CET shadow stacks or indirect branch tracking, then EDECCSSA also changes the current CET
state save frame. This instruction leaf can only be executed inside an enclave.

EDECCSSA Memory Parameter Semantics
<table>
	<tr>
		<td><b>TCS</b></td>
	</tr>
	<tr>
		<td>Read/Write access by Enclave</td>
	</tr>
</table>

The instruction faults if any of the following:

EDECCSSA Faulting Conditions
<table>
	<tr>
		<td><b>TCS.CSSA is 0.</b></td>
		<td><b>TCS is not valid or available or locked.</b></td>
	</tr>
	<tr>
		<td>The SSA frame is not valid or in use.</td>
		<td></td>
	</tr>
</table>

Concurrency Restrictions

Table 41-56.  Base Concurrency Restrictions of EDECCSSA
<table>
	<tr>
		<td rowspan=2><b>Leaf</b></td>
		<td rowspan=2><b>Parameter</b></td>
		<td colspan=2><b>Base Concurrency Restrictions</b></td>
	</tr>
	<tr>
		<td>Access</td>
		<td>On Conflict</td>
	</tr>
	<tr>
		<td>EDECCSSA</td>
		<td>TCS [CR_TCS_PA]</td>
		<td>Shared</td>
		<td>#GP</td>
	</tr>
</table>

Table 41-57. Additional Concurrency Restrictions of EDECCSSA
<table>
	<tr>
		<td rowspan=3><b>Leaf</b></td>
		<td rowspan=3><b>Parameter</b></td>
		<td colspan=6><b>Additional Concurrency Restrictions</b></td>
	</tr>
	<tr>
		<td colspan=2>vs. EACCEPT, EACCEPTCOPY, EMODPE, EMODPR, EMODT</td>
		<td colspan=2>vs. EADD, EEXTEND, EINIT</td>
		<td colspan=2>vs. ETRACK</td>
	</tr>
	<tr>
		<td>Access</td>
		<td>On Conflict</td>
		<td>Access</td>
		<td>On Conflict</td>
		<td>Access</td>
		<td>On Conflict</td>
	</tr>
	<tr>
		<td>EDECCSSA</td>
		<td>TCS [CR_TCS_PA]</td>
		<td>Concurrent</td>
		<td></td>
		<td>Concurrent</td>
		<td></td>
		<td>Concurrent</td>
		<td></td>
	</tr>
</table>

Vol. 3D 41-83
INTEL® SGX INSTRUCTION REFERENCES

### Operation


#### Temp Variables in EDECCSSA Operational Flow

```java
```
<table>
	<tr>
		<td><b>Name</b></td>
		<td><b>Type</b></td>
		<td><b>Size (bits)</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>TMP_SSA</td>
		<td>Effective Address</td>
		<td>32/64</td>
		<td>Address of current SSA frame.</td>
	</tr>
	<tr>
		<td>TMP_XSIZE</td>
		<td>Integer</td>
		<td>64</td>
		<td>Size of XSAVE area based on SECS.ATTRIBUTES.XFRM.</td>
	</tr>
	<tr>
		<td>TMP_SSA_PAGE</td>
		<td>Effective Address</td>
		<td>32/64</td>
		<td>Pointer used to iterate over the SSA pages in the target frame.</td>
	</tr>
	<tr>
		<td>TMP_GPR</td>
		<td>Effective Address</td>
		<td>32/64</td>
		<td>Address of the GPR area within the target SSA frame.</td>
	</tr>
	<tr>
		<td>TMP_XSAVE_PAGE_PA_n</td>
		<td>Physical Address</td>
		<td>32/64</td>
		<td>Physical address of the nth page within the target SSA frame.</td>
	</tr>
	<tr>
		<td>TMP_CET_SAVE_AREA</td>
		<td>Effective Address</td>
		<td>32/64</td>
		<td>Address of the current CET save area.</td>
	</tr>
	<tr>
		<td>TMP_CET_SAVE_PAGE</td>
		<td>Effective Address</td>
		<td>32/64</td>
		<td>Address of the current CET save area page.</td>
	</tr>
</table>

```java
(* Check concurrency of TCS operation *)
IF (Other Intel SGX instructions are operating on TCS)
    THEN #GP(0); FI;
IF (CR_TCS_PA.CSSA = 0)
    THEN #GP(0); FI;
(* Compute linear address of SSA frame *)
TMP_SSA ← CR_TCS_PA.OSSA + CR_ACTIVE_SECS.BASEADDR + 4096 * CR_ACTIVE_SECS.SSAFRAMESIZE * (CR_TCS_PA.CSSA - 1);
TMP_XSIZE ← compute_XSAVE_frame_size(CR_ACTIVE_SECS.ATTRIBUTES.XFRM);
FOR EACH TMP_SSA_PAGE = TMP_SSA to TMP_SSA + TMP_XSIZE
    (* Check page is read/write accessible *)
    Check that DS:TMP_SSA_PAGE is read/write accessible;
    If a fault occurs, release locks, abort and deliver that fault;
    IF (DS:TMP_SSA_PAGE does not resolve to EPC page)
        THEN #PF(DS:TMP_SSA_PAGE); FI;
    IF (EPCM(DS:TMP_SSA_PAGE).VALID = 0)
        THEN #PF(DS:TMP_SSA_PAGE); FI;
    IF (EPCM(DS:TMP_SSA_PAGE).BLOCKED = 1)
        THEN #PF(DS:TMP_SSA_PAGE); FI;
    IF ((EPCM(DS:TMP_SSA_PAGE).PENDING = 1) or (EPCM(DS:TMP_SSA_PAGE_.MODIFIED = 1))
        THEN #PF(DS:TMP_SSA_PAGE); FI;
    IF ( ( EPCM(DS:TMP_SSA_PAGE).ENCLAVEADDRESS ≠ DS:TMPSSA_PAGE) or
    (EPCM(DS:TMP_SSA_PAGE).PT ≠ PT_REG) or
    (EPCM(DS:TMP_SSA_PAGE).ENCLAVESECS ≠ EPCM(CR_TCS_PA).ENCLAVESECS) or
    (EPCM(DS:TMP_SSA_PAGE).R = 0) or (EPCM(DS:TMP_SSA_PAGE).W = 0))
        THEN #PF(DS:TMP_SSA_PAGE); FI;
    TMP_XSAVE_PAGE_PA_n ← Physical_Address(DS:TMP_SSA_PAGE);
ENDFOR
(* Compute address of GPR area*)
TMP_GPR ← TMP_SSA + 4096 * CR_ACTIVE_SECS.SSAFRAMESIZE - sizeof(GPRSGX_AREA);
    41-84 Vol. 3D
```
```java
                            INTEL® SGX INSTRUCTION REFERENCES
Check that DS:TMP_SSA_PAGE is read/write accessible;
If a fault occurs, release locks, abort and deliver that fault;
IF (DS:TMP_GPR does not resolve to EPC page)
    THEN #PF(DS:TMP_GPR); FI;
IF (EPCM(DS:TMP_GPR).VALID = 0)
    THEN #PF(DS:TMP_GPR); FI;
IF (EPCM(DS:TMP_GPR).BLOCKED = 1)
    THEN #PF(DS:TMP_GPR); FI;
IF ((EPCM(DS:TMP_GPR).PENDING = 1) or (EPCM(DS:TMP_GPR).MODIFIED = 1))
    THEN #PF(DS:TMP_GPR); FI;
IF ( ( EPCM(DS:TMP_GPR).ENCLAVEADDRESS ≠ DS:TMP_GPR) or
    (EPCM(DS:TMP_GPR).PT ≠ PT_REG) or
    (EPCM(DS:TMP_GPR).ENCLAVESECS ≠ EPCM(CR_TCS_PA).ENCLAVESECS) or
    (EPCM(DS:TMP_GPR).R = 0) or (EPCM(DS:TMP_GPR).W = 0) )
        THEN #PF(DS:TMP_GPR); FI;
IF (TMP_MODE64 = 0)
    THEN
        IF (TMP_GPR + (sizeof(GPRSGX_AREA) -1) is not in DS segment)
            THEN #GP(0); FI;
FI;
IF (CPUID.12H.01H:EAX[6] = 1)
    THEN
        IF ((CR_ACTIVE_SECS.CET_ATTRIBUTES.SH_STK_EN == 1) OR (CR_ACTIVE_SECS.CET_ATTRIBUTES.ENDBR_EN == 1))
            THEN
                (* Compute linear address of what will become new CET state save area and cache its PA *)
                TMP_CET_SAVE_AREA ← CR_TCS_PA.OCETSSA + CR_ACTIVE_SECS.BASEADDR + (CR_TCS_PA.CSSA - 1) * 16;
                TMP_CET_SAVE_PAGE ← TMP_CET_SAVE_AREA & ~0xFFF;
                Check the TMP_CET_SAVE_PAGE page is read/write accessible
                If fault occurs release locks, abort and deliver fault
                (* read the EPCM VALID, PENDING, MODIFIED, BLOCKED and PT fields atomically *)
                IF ((DS:TMP_CET_SAVE_PAGE Does NOT RESOLVE TO EPC PAGE) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).VALID = 0) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).PENDING = 1) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).MODIFIED = 1) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).BLOCKED = 1) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).R = 0) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).W = 0) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).ENCLAVEADDRESS ≠ DS:TMP_CET_SAVE_PAGE) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).PT ≠ PT_SS_REST) OR
                (EPCM(DS:TMP_CET_SAVE_PAGE).ENCLAVESECS ≠ EPCM(CR_TCS_PA).ENCLAVESECS))
            THEN #PF(DS:TMP_CET_SAVE_PAGE); FI;
        FI;
FI;
(* At this point, the instruction is guaranteed to complete *)
CR_TCS_PA.CSSA ← CR_TCS_PA.CSSA - 1;
CR_GPR_PA ← Physical_Address(DS:TMP_GPR);
FOR EACH TMP_XSAVE_PAGE_n
    CR_XSAVE_PAGE_n ← TMP_XSAVE_PAGE_PA_n;
                            Vol. 3D 41-85
```
```java
INTEL® SGX INSTRUCTION REFERENCES
ENDFOR
IF (CPUID.12H.01H:EAX[6] = 1)
    THEN
        IF ((TMP_SECS.CET_ATTRIBUTES.SH_STK_EN == 1) OR
        (TMP_SECS.CET_ATTRIBUTES.ENDBR_EN == 1))
            THEN
                CR_CET_SAVE_AREA_PA ← Physical_Address(DS:TMP_CET_SAVE_AREA);
        FI;
FI;
```
### Flags Affected

None

### Protected Mode Exceptions

<p>#GP(0)
If executed outside an enclave.
If CR_TCS_PA.CSSA = 0.
<p>#PF(error code)
If a page fault occurs in accessing memory.
If one or more pages of the target SSA frame are not readable/writable, or do not resolve to a
valid PT_REG EPC page.
If CET is enabled for the enclave and the target CET SSA frame is not readable/writable, or
does not resolve to a valid PT_REG EPC page.

### 64-Bit Mode Exceptions

<p>#GP(0)
If executed outside an enclave.
If CR_TCS_PA.CSSA = 0.
<p>#PF(error code)
If a page fault occurs in accessing memory.
If one or more pages of the target SSA frame are not readable/writable, or do not resolve to a
valid PT_REG EPC page.
If CET is enabled for the enclave and the target CET SSA frame is not readable/writable, or
does not resolve to a valid PT_REG EPC page.

41-86 Vol. 3D

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
