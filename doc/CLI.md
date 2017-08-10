

# CLI

<p align="right">Intel Architecture Software Developer's Manual (July 2017)</p>

CLI -  Clear Interrupt Flag
<table>
	<tr>
		<td><b>Opcode</b></td>
		<td><b>Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64-bit Mode</b></td>
		<td><b>Compat/ Leg Mode</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>FA</td>
		<td>CLI</td>
		<td>ZO</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Clear interrupt flag; interrupts disabled when interrupt flag cleared.</td>
	</tr>
</table>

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

If protected-mode virtual interrupts are not enabled, CLI clears the IF flag in the EFLAGS register. No other flags
are affected. Clearing the IF flag causes the processor to ignore maskable external interrupts. The IF flag and the
CLI and STI instruction have no affect on the generation of exceptions and NMI interrupts.

When protected-mode virtual interrupts are enabled, CPL is 3, and IOPL is less than 3; CLI clears the VIF flag in the
EFLAGS register, leaving IF unaffected. Table 3-7 indicates the action of the CLI instruction depending on the
processor operating mode and the CPL/IOPL of the running program or procedure.

Operation is the same in all modes.

Table 3-7.  Decision Table for CLI Results
<table>
	<tr>
		<td><b>PE</b></td>
		<td><b>VM</b></td>
		<td><b>IOPL</b></td>
		<td><b>CPL</b></td>
		<td><b>PVI</b></td>
		<td><b>VIP</b></td>
		<td><b>VME</b></td>
		<td><b>CLI Result</b></td>
	</tr>
	<tr>
		<td>0</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>IF = 0</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td>≥ CPL</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>IF = 0</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td>< CPL</td>
		<td>3</td>
		<td>1</td>
		<td>X</td>
		<td>X</td>
		<td>VIF = 0</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td>< CPL</td>
		<td>< 3</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>GP Fault</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td>< CPL</td>
		<td>X</td>
		<td>0</td>
		<td>X</td>
		<td>X</td>
		<td>GP Fault</td>
	</tr>
	<tr>
		<td>1</td>
		<td>1</td>
		<td>3</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>IF = 0</td>
	</tr>
	<tr>
		<td>1</td>
		<td>1</td>
		<td>< 3</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>1</td>
		<td>VIF = 0</td>
	</tr>
	<tr>
		<td>1</td>
		<td>1</td>
		<td>< 3</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>0</td>
		<td>GP Fault</td>
	</tr>
</table>

* X = This setting has no impact.


### Operation

```java
IF PE = 0
    THEN
        IF ← 0; (* Reset Interrupt Flag *)
    ELSE
        IF VM = 0;
            THEN
                IF IOPL ≥ CPL
                    THEN
                        IF ← 0; (* Reset Interrupt Flag *)
                ELSE
                    IF ((IOPL < CPL) and (CPL = 3) and (PVI = 1))
                        THEN
                            VIF ← 0; (* Reset Virtual Interrupt Flag *)
                        ELSE
                            #GP(0);
                    FI;
                FI;
            ELSE (* VM = 1 *)
                IF IOPL = 3
                    THEN
                        IF ← 0; (* Reset Interrupt Flag *)
                    ELSE 
                        IF (IOPL < 3) AND (VME = 1)
                            THEN
                            VIF ← 0; (* Reset Virtual Interrupt Flag *)
                            ELSE
                            #GP(0);
                        FI;
                FI;
        FI;
FI;
```

### Flags Affected

If protected-mode virtual interrupts are not enabled, IF is set to 0 if the CPL is equal to or less than the IOPL; other-
wise, it is not affected. Other flags are unaffected.

When protected-mode virtual interrupts are enabled, CPL is 3, and IOPL is less than 3; CLI clears the VIF flag in the
EFLAGS register, leaving IF unaffected. Other flags are unaffected.


### Protected Mode Exceptions


\#GP(0)
If the CPL is greater (has less privilege) than the IOPL of the current program or procedure.
\#UD
If the LOCK prefix is used.


### Real-Address Mode Exceptions


\#UD
If the LOCK prefix is used.


### Virtual-8086 Mode Exceptions


\#GP(0)
If the CPL is greater (has less privilege) than the IOPL of the current program or procedure.
\#UD
If the LOCK prefix is used.


### Compatibility Mode Exceptions


Same exceptions as in protected mode.


### 64-Bit Mode Exceptions


\#GP(0)
If the CPL is greater (has less privilege) than the IOPL of the current program or procedure.
\#UD
If the LOCK prefix is used.
