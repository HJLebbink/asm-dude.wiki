

# STI

<p align="right">Intel Architecture Software Developer's Manual (July 2017)</p>

STI - Set Interrupt Flag
<table>
	<tr>
		<td><b>Opcode</b></td>
		<td><b>Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64-Bit Mode</b></td>
		<td><b>Compat/ Leg Mode</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>FB</td>
		<td>STI</td>
		<td>ZO</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Set interrupt flag; external, maskable interrupts enabled at the end of the next instruction.</td>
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

If protected-mode virtual interrupts are not enabled, STI sets the interrupt flag (IF) in the EFLAGS register. After
the IF flag is set, the processor begins responding to external, maskable interrupts after the next instruction is
executed. The delayed effect of this instruction is provided to allow interrupts to be enabled just before returning
from a procedure (or subroutine). For instance, if an STI instruction is followed by an RET instruction, the RET
instruction is allowed to execute before external interrupts are recognized1. If the STI instruction is followed by a
CLI instruction (which clears the IF flag), the effect of the STI instruction is negated.

The IF flag and the STI and CLI instructions do not prohibit the generation of exceptions and NMI interrupts. NMI
interrupts (and SMIs) may be blocked for one macroinstruction following an STI.

When protected-mode virtual interrupts are enabled, CPL is 3, and IOPL is less than 3; STI sets the VIF flag in the
EFLAGS register, leaving IF unaffected.

Table 4-19 indicates the action of the STI instruction depending on the processor’s mode of operation and the
CPL/IOPL settings of the running program or procedure.

Operation is the same in all modes.

Table 4-19.  Decision Table for STI Results
<table>
	<tr>
		<td><b>CR0.PE</b></td>
		<td><b></b></td>
		<td><b></b></td>
		<td><b>CS.CPL</b></td>
		<td><b>CR4.PVI</b></td>
		<td><b>EFLAGS.VIP</b></td>
		<td><b>CR4.VME</b></td>
		<td><b>STI Result</b></td>
	</tr>
	<tr>
		<td>0</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>IF = 1</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td>≥ CPL</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>X</td>
		<td>IF = 1</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td>< CPL</td>
		<td>3</td>
		<td>1</td>
		<td>X</td>
		<td>X</td>
		<td>VIF = 1</td>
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
		<td>0</td>
		<td>< CPL</td>
		<td>X</td>
		<td>X</td>
		<td>1</td>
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
		<td>IF = 1</td>
	</tr>
	<tr>
		<td>1</td>
		<td>1</td>
		<td>< 3</td>
		<td>X</td>
		<td>X</td>
		<td>0</td>
		<td>1</td>
		<td>VIF = 1</td>
	</tr>
	<tr>
		<td>1</td>
		<td>1</td>
		<td>< 3</td>
		<td>X</td>
		<td>X</td>
		<td>1</td>
		<td>X</td>
		<td>GP Fault</td>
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

X = This setting has no impact.

1. The STI instruction delays recognition of interrupts only if it is executed with EFLAGS.IF = 0. In a sequence of STI instructions, only
the first instruction in the sequence is guaranteed to delay interrupts.
In the following instruction sequence, interrupts may be recognized before RET executes:
STI
STI
RET


### Operation

```java
IF PE = 0  (* Executing in real-address mode *)
    THEN 
        IF ← 1; (* Set Interrupt Flag *)
    ELSE  (* Executing in protected mode or virtual-8086 mode *)
        IF VM = 0  (* Executing in protected mode*)
            THEN
                IF IOPL ≥ CPL
                    THEN
                        IF ← 1;  (* Set Interrupt Flag *)
                ELSE
                    IF (IOPL < CPL) and (CPL = 3) and (PVI = 1)
                        THEN 
                            VIF ← 1;  (* Set Virtual Interrupt Flag *)
                        ELSE 
                            #GP(0);
                    FI;
                FI;
            ELSE  (* Executing in Virtual-8086 mode *)
                IF IOPL = 3
                    THEN
                        IF ← 1;  (* Set Interrupt Flag *)
                ELSE 
                    IF ((IOPL < 3) and (VIP = 0) and (VME = 1))
                        THEN
                            VIF ← 1;  (* Set Virtual Interrupt Flag *)
                    ELSE
                        #GP(0); (* Trap to virtual-8086 monitor *)
                    FI;)
                FI;
        FI; 
FI;
```

### Flags Affected

The IF flag is set to 1; or the VIF flag is set to 1. Other flags are unaffected.


### Protected Mode Exceptions


\#GP(0)
If the CPL is greater (has less privilege) than the IOPL of the current program or procedure.
\#UD
If the LOCK prefix is used.


### Real-Address Mode Exceptions


\#UD
If the LOCK prefix is used.


### Virtual-8086 Mode Exceptions


Same exceptions as in protected mode.


### Compatibility Mode Exceptions


Same exceptions as in protected mode.


### 64-Bit Mode Exceptions


Same exceptions as in protected mode.
