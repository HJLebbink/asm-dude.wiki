<b>FCOMI / FCOMIP / FUCOMI / FUCOMIP</b> — Compare Floating-Point Values and Set EFLAGS
<table>
	<tr>
		<td><b>Opcode</b></td>
		<td><b>Instruction</b></td>
		<td><b>64-Bit Mode</b></td>
		<td><b>Compat/ Leg Mode</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>DB F0+i</td>
		<td>FCOMI ST, ST(i)</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Compare ST(0) with ST(i) and set status flags accordingly.</td>
	</tr>
	<tr>
		<td>DF F0+i</td>
		<td>FCOMIP ST, ST(i)</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Compare ST(0) with ST(i), set status flags accordingly, and pop register stack.</td>
	</tr>
	<tr>
		<td>DB E8+i</td>
		<td>FUCOMI ST, ST(i)</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Compare ST(0) with ST(i), check for ordered values, and set status flags accordingly.</td>
	</tr>
	<tr>
		<td>DF E8+i</td>
		<td>FUCOMIP ST, ST(i)</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Compare ST(0) with ST(i), check for ordered values, set status flags accordingly, and pop register stack.</td>
	</tr>
</table>


### Description

Performs an unordered comparison of the contents of registers ST(0) and ST(i) and sets the status flags ZF, PF, and
CF in the EFLAGS register according to the results (see the table below). The sign of zero is ignored for compari-sons, so that –0.0 is equal to +0.0.

Table 3-24.  FCOMI/FCOMIP/ FUCOMI/FUCOMIP Results
<table>
	<tr>
		<td><b>Comparison Results*</b></td>
		<td><b>ZF</b></td>
		<td><b>PF</b></td>
		<td><b>CF</b></td>
	</tr>
	<tr>
		<td>ST0 > ST(i)</td>
		<td>0</td>
		<td>0</td>
		<td>0</td>
	</tr>
	<tr>
		<td>ST0 < ST(i)</td>
		<td>0</td>
		<td>0</td>
		<td>1</td>
	</tr>
	<tr>
		<td>ST0 = ST(i)</td>
		<td>1</td>
		<td>0</td>
		<td>0</td>
	</tr>
	<tr>
		<td>Unordered**</td>
		<td>1</td>
		<td>1</td>
		<td>1</td>
	</tr>
</table>

\* See the IA-32 Architecture Compatibility section below.
\*\* Flags not set if unmasked invalid-arithmetic-operand (\#IA) exception is generated.

An unordered comparison checks the class of the numbers being compared (see “FXAM—Examine Floating-Point”
in this chapter). The FUCOMI/FUCOMIP instructions perform the same operations as the FCOMI/FCOMIP instructions. The only difference is that the FUCOMI/FUCOMIP instructions raise the invalid-arithmetic-operand exception
(\#IA) only when either or both operands are an SNaN or are in an unsupported format; QNaNs cause the condition
code flags to be set to unordered, but do not cause an exception to be generated. The FCOMI/FCOMIP instructions
raise an invalid-operation exception when either or both of the operands are a NaN value of any kind or are in an
unsupported format.

If the operation results in an invalid-arithmetic-operand exception being raised, the status flags in the EFLAGS
register are set only if the exception is masked.

The FCOMI/FCOMIP and FUCOMI/FUCOMIP instructions set the OF, SF, and AF flags to zero in the EFLAGS register
(regardless of whether an invalid-operation exception is detected).

The FCOMIP and FUCOMIP instructions also pop the register stack following the comparison operation. To pop the
register stack, the processor marks the ST(0) register as empty and increments the stack pointer (TOP) by 1.

This instruction’s operation is the same in non-64-bit modes and 64-bit mode.

The FCOMI/FCOMIP/FUCOMI/FUCOMIP instructions were introduced to the IA-32 Architecture in the P6 family
processors and are not available in earlier IA-32 processors.

FCOMI/FCOMIP/ FUCOMI/FUCOMIP—Compare Floating-Point Values and Set EFLAGS

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
