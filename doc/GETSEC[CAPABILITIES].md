<b>GETSEC[CAPABILITIES]</b> — Report the SMX Capabilities
<table>
	<tr>
		<td><b>Opcode</b></td>
		<td><b>Instruction</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>NP 0F 37 (EAX = 0)</td>
		<td>GETSEC[CAPABILITIES]</td>
		<td>Report the SMX capabilities. The capabilities index is input in EBX with the result returned in EAX.</td>
	</tr>
</table>


### Description

The GETSEC[CAPABILITIES] function returns a bit vector of supported GETSEC leaf functions. The CAPABILITIES
leaf of GETSEC is selected with EAX set to 0 at entry. EBX is used as the selector for returning the bit vector field in
EAX. GETSEC[CAPABILITIES] may be executed at all privilege levels, but the CR4.SMXE bit must be set or an undefined opcode exception (\#UD) is returned.

With EBX = 0 upon execution of GETSEC[CAPABILITIES], EAX returns the a bit vector representing status on the
®
presence of a Intel TXT-capable chipset and the first 30 available GETSEC leaf functions. The format of the
returned bit vector is provided in Table 7-3.
®
If bit 0 is set to 1, then an Intel TXT-capable chipset has been sampled present by the processor. If bits in the range
of 1-30 are set, then the corresponding GETSEC leaf function is available. If the bit value at a given bit index is 0,
then the GETSEC leaf function corresponding to that index is unsupported and attempted execution results in a
\#UD.

Bit 31 of EAX indicates if further leaf indexes are supported. If the Extended Leafs bit 31 is set, then additional leaf
functions are accessed by repeating GETSEC[CAPABILITIES] with EBX incremented by one. When the most signifi-cant bit of EAX is not set, then additional GETSEC leaf functions are not supported; indexing EBX to a higher value
results in EAX returning zero.

Table 7-3.  GETSEC Capability Result Encoding (EBX = 0)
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


### Operation

```java
IF (CR4.SMXE=0)
    THEN #UD;
ELSIF (in VMX non-root operation)
    THEN VM Exit (reason=”GETSEC instruction”);
IF (EBX=0) THEN
        BitVector ← 0;
        IF (TXT chipset present)
            BitVector[Chipset present] ← 1;
        IF (ENTERACCS Available)
            THEN BitVector[ENTERACCS] ← 1;
        IF (EXITAC Available)
            THEN BitVector[EXITAC] ← 1;
        IF (SENTER Available)
            THEN BitVector[SENTER] ← 1;
        IF (SEXIT Available)
            THEN BitVector[SEXIT] ← 1;
        IF (PARAMETERS Available)
            THEN BitVector[PARAMETERS] ← 1;
        IF (SMCTRL Available)
            THEN BitVector[SMCTRL] ← 1;
        IF (WAKEUP Available)
            THEN BitVector[WAKEUP] ← 1;
        EAX ← BitVector;
ELSE
    EAX ← 0;
END;;
```
### Flags Affected

None.

Use of Prefixes

LOCK
Causes \#UD.
REP\*
Cause \#UD (includes REPNE/REPNZ and REP/REPE/REPZ).
Operand size
Causes \#UD.
NP
66/F2/F3 prefixes are not allowed.
Segment overrides Ignored.
Address size
Ignored.
REX
Ignored.

### Protected Mode Exceptions

<p>#UD
If CR4.SMXE = 0.

### Real-Address Mode Exceptions

<p>#UD
If CR4.SMXE = 0.

### Virtual-8086 Mode Exceptions

<p>#UD
If CR4.SMXE = 0.

### Compatibility Mode Exceptions

<p>#UD
If CR4.SMXE = 0.

### 64-Bit Mode Exceptions

<p>#UD
If CR4.SMXE = 0.

Reason (GETSEC)
If in VMX non-root operation.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
