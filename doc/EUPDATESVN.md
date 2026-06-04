INTEL® SGX INSTRUCTION REFERENCES
<b>EUPDATESVN</b> — Update CR_CPUSVN
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EAX = 18H ENCLS[EUPDATESVN]</td>
		<td>None</td>
		<td>V/V</td>
		<td>Bit 10</td>
		<td>This leaf function updates the CR_CPUSVN if microcode has been updated and EPC is ready.</td>
	</tr>
</table>


### Description

If EPC is ready for SVN update, this leaf function updates CR_CPUSVN to the currently loaded microcode update
SVN and generates new cryptographic assets. The EPC is ready when no page in the EPC is valid. EREMOVE should
be used to mark all pages as unused.

It is the responsibility of system software to ensure that no other thread is executing or attempts to execute any
ENCLS leaf while executing EUPDATESVN. Concurrency violations between EUPDATESVN and some ENCLS leaves
may cause the ENCLS leaf to generate \#GP(0) in ways unexpected to legacy software. System software should also
prevent unnecessary software from having access to EUPDATESVN. For example, enable ENCLS exiting should be
used to prevent VMs that are not part of the management system software from using EUPDATESVN.

The EUPDATESVN leaf function fails if an ENCLS instruction is in progress on any thread, the EPC is not ready for
an update, or there is insufficient entropy in the random number generator. The ZF flag will be set to indicate an
error and a code returned in RAX. If EUPDATESVN was successful but CR_CPUSVN was already up to date, the CF
flag will be set and RAX will indicate that no update occurred.

If insufficient entropy causes a failure, software should repeat the instruction.

The error codes are:

Table 41-44.  EUPDATESVN Return Value in RAX
<table>
	<tr>
		<td><b>Error Code (see Table 41-3)</b></td>
		<td><b>Value</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>No Error</td>
		<td>0</td>
		<td>EUPDATESVN successful.</td>
	</tr>
	<tr>
		<td>SGX_EPC_PAGE_CONFLICT</td>
		<td>7</td>
		<td>An instruction concurrency rule was violated.</td>
	</tr>
	<tr>
		<td>SGX_INSUFFICIENT_ENTROPY</td>
		<td>29</td>
		<td>RNG contains insufficient entropy.</td>
	</tr>
	<tr>
		<td>SGX_EPC_NOT_READY</td>
		<td>30</td>
		<td>EPC is not ready for SVN update.</td>
	</tr>
	<tr>
		<td>SGX_NO_UPDATE</td>
		<td>31</td>
		<td>EUPDATESVN was successful, but CR_CPUSVN was not updated because the current SVN is older than CR_CPUSVN.</td>
	</tr>
</table>

Concurrency Restrictions

Table 41-45. Base Concurrency Restrictions of EUPDATESVN
<table>
	<tr>
		<td rowspan=2><b>Leaf</b></td>
		<td colspan=2><b>Base Concurrency Restrictions</b></td>
	</tr>
	<tr>
		<td>Access</td>
		<td>On Conflict</td>
	</tr>
	<tr>
		<td>EUPDATESVN</td>
		<td>Exclusive</td>
		<td>SGX_EPC_PAGE_CONFLICT</td>
	</tr>
</table>

Table 41-46.  Additional Concurrency Restrictions of EUPDATESVN
<table>
	<tr>
		<td rowspan=3><b>Leaf</b></td>
		<td colspan=2><b>Additional Concurrency Restrictions</b></td>
	</tr>
	<tr>
		<td colspan=2>vs. EADD, EAUG, ECREATE, ELDB, EPA, EREMOVE, EWB</td>
	</tr>
	<tr>
		<td>Access</td>
		<td>On Conflict</td>
	</tr>
	<tr>
		<td>EUPDATESVN</td>
		<td>Exclusive</td>
		<td>SGX_EPC_PAGE_CONFLICT</td>
	</tr>
</table>

Vol. 3D 41-67
INTEL® SGX INSTRUCTION REFERENCES

### Operation


#### Temp Variables in EUPDATESVN Operational Flow

```java
```
<table>
	<tr>
		<td><b>Name</b></td>
		<td><b>Type</b></td>
		<td><b>Size (Bytes)</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>TMP_CPUSVN</td>
		<td>CPUSVN</td>
		<td>16</td>
		<td>Temporary copy of CR_CPUSVN prior to update.</td>
	</tr>
	<tr>
		<td>TMP_KEY</td>
		<td>Key</td>
		<td>16</td>
		<td>Temporary copy of new paging key.</td>
	</tr>
</table>

```java
RFLAGS.ZF,CF,PF,AF,OF,SF ← 0;
RAX ← 0;
IF (Other logical processor is executing an SGX instruction that accesses EPC) THEN
    RFLAGS.ZF ← 1
    RAX ← SGX_EPC_PAGE_CONFLICT;
    GOTO ERROR_EXIT;
FI
(* Verify EPC is ready *)
IF (the EPC contains any valid pages) THEN
    RFLAGS.ZF ← 1;
    RAX ← SGX_EPC_NOT_READY;
    GOTO ERROR_EXIT;
FI
(* Refresh paging key *)
TMP_KEY = (* Generate a 128-bit cryptographically random number *)
IF (insufficient entropy available) THEN
    RFLAGS.ZF ← 1;
    RAX ← SGX_INSUFFICIENT_ENTROPY;
    GOTO ERROR_EXIT;
FI
(* Commit *)
TMP_CPUSVN ← CR_CPUSVN;
(* Update CR_CPUSVN to reflect current microcode update SVN *)
(* Determine if info status is needed *)
IF (TMP_CPUSVN = CR_CPUSVN) THEN
    RFLAGS.CF ← 1;
    RAX ← SGX_NO_UPDATE;
ELSE
        CR_BASE_PK ← TMP_KEY[127:0];
FI
ERROR_EXIT:
```
### Flags Affected

ZF is set if an error occurs; otherwise, cleared.

CF is set when the instruction is completed successfully and no SVN update was needed.

PF, AF, OF, and SF are cleared.

41-68 Vol. 3D

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
