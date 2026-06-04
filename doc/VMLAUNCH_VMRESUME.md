VMX INSTRUCTION REFERENCE
<b>VMLAUNCH / VMRESUME</b> — Launch/Resume Virtual Machine
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/En</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>0F 01 C2 VMLAUNCH</td>
		<td>ZO</td>
		<td>Launch virtual machine managed by current VMCS.</td>
	</tr>
	<tr>
		<td>0F 01 C3 VMRESUME</td>
		<td>ZO</td>
		<td>Resume virtual machine managed by current VMCS.</td>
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
		<td>ZO</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
</table>


### Description

Effects a VM entry managed by the current VMCS.

 * VMLAUNCH fails if the launch state of current VMCS is not “clear”. If the instruction is successful, it sets the
launch state to “launched.”

 * VMRESUME fails if the launch state of the current VMCS is not “launched.”

If VM entry is attempted, the logical processor performs a series of consistency checks as detailed in Chapter 29,
“VM Entries.” Failure to pass checks on the VMX controls or on the host-state area passes control to the instruction
following the VMLAUNCH or VMRESUME instruction. If these pass but checks on the guest-state area fail, the logical
processor loads state from the host-state area of the VMCS, passing control to the instruction referenced by the RIP
field in the host-state area.

VM entry is not allowed when events are blocked by MOV SS or POP SS. Neither VMLAUNCH nor VMRESUME should
be used immediately after either MOV to SS or POP to SS.

### Operation

```java
IF (not in VMX operation) or (CR0.PE = 0) or (RFLAGS.VM = 1) or (IA32_EFER.LMA = 1 and CS.L = 0)
    THEN #UD;
ELSIF in VMX non-root operation
    THEN VMexit;
ELSIF CPL > 0
    THEN #GP(0);
ELSIF current-VMCS pointer is not valid
    THEN VMfailInvalid;
ELSIF events are being blocked by MOV SS
    THEN VMfailValid(VM entry with events blocked by MOV SS);
ELSIF (VMLAUNCH and launch state of current VMCS is not “clear”)
    THEN VMfailValid(VMLAUNCH with non-clear VMCS);
ELSIF (VMRESUME and launch state of current VMCS is not “launched”)
    THEN VMfailValid(VMRESUME with non-launched VMCS);
    ELSE
        Check settings of VMX controls and host-state area;
        IF invalid settings
            THEN VMfailValid(VM entry with invalid VMX-control field(s)) or
                    VMfailValid(VM entry with invalid host-state field(s)) or
                    VMfailValid(VM entry with invalid executive-VMCS pointer)) or
                    VMfailValid(VM entry with non-launched executive VMCS) or
                    VMfailValid(VM entry with executive-VMCS pointer not VMXON pointer) or
33-14 Vol. 3C
```
```java
                            VMX INSTRUCTION REFERENCE
                    VMfailValid(VM entry with invalid VM-execution control fields in executive
                    VMCS)
                    as appropriate;
            ELSE
                Attempt to load guest state and PDPTRs as appropriate;
                clear address-range monitoring;
                IF failure in checking guest state or PDPTRs
                    THEN VM entry fails (see Section 29.8);
                    ELSE
                        Attempt to load MSRs from VM-entry MSR-load area;
                        IF failure
                            THEN VM entry fails
                            (see Section 29.8);
                            ELSE
                            IF VMLAUNCH
                            THEN launch state of VMCS ← “launched”;
                            FI;
                            IF in SMM and “entry to SMM” VM-entry control is 0
                            THEN
                            IF “deactivate dual-monitor treatment” VM-entry
                            control is 0
                            THEN SMM-transfer VMCS pointer ←
                            current-VMCS pointer;
                            FI;
                            IF executive-VMCS pointer is VMXON pointer
                            THEN current-VMCS pointer ←
                            ELSE current-VMCS pointer ←
                            executive-VMCS pointer;
                            FI;
                            leave SMM;
                            FI;
                            VM entry succeeds;
                        FI;
                FI;
        FI;
FI;
Further details of the operation of the VM-entry appear in Chapter 29.
```
### Flags Affected

See the operation section and Section 33.2.

### Protected Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
<p>#UD
If executed outside VMX operation.

### Real-Address Mode Exceptions

<p>#UD
The VMLAUNCH and VMRESUME instructions are not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The VMLAUNCH and VMRESUME instructions are not recognized in virtual-8086 mode.

33-15 Vol. 3C
VMX INSTRUCTION REFERENCE

### Compatibility Mode Exceptions

<p>#UD
The VMLAUNCH and VMRESUME instructions are not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
<p>#UD
If executed outside VMX operation.

33-16 Vol. 3C

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
