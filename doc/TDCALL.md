```java
                            SECURE ARBITRATION MODE (SEAM)
<b>TDCALL</b> — Call SEAM Module
```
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
		<td>66 0F 01 CC</td>
		<td>TDCALL</td>
		<td>ZO</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Call SEAM monitor from SEAM guest.</td>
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
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

TDCALL is a privileged instruction that allows software running in SEAM non-root operation to call software running
in SEAM root operation. The instruction can be executed only in SEAM non-root operation or VMX non-root operation.

In SEAM non-root operation or VMX non-root operation, execution causes a VM exit with exit reason 77 (TDCALL).

### Operation

```java
IF not in SEAM non-root operation and not in VMX non-root operation
    THEN #UD;
ELSIF CPL > 0
    THEN #GP(0);
    ELSE VM exit;
FI;
```
### Flags Affected

None.

### Protected Mode Exceptions

<p>#UD
If executed outside VMX non-root operation and outside SEAM non-root operation.
<p>#GP(0)
If the current privilege level is not 0.

### Real-Address Mode Exceptions

<p>#UD
If executed outside VMX non-root operation and outside SEAM non-root operation.

### Virtual-8086 Mode Exceptions

<p>#UD
If executed outside VMX non-root operation and outside SEAM non-root operation.
<p>#GP(0)
If executed in VMX non-root operation or in SEAM non-root operation.

### Compatibility Mode Exceptions

Same as protected mode exceptions.

### 64-Bit Mode Exceptions

Same as protected mode exceptions.

Vol. 3C 35-9
INTEL® PROCESSOR TRACE

Table 36-51.  Event Data Packet Definition (Contd.)
<table>
	<tr>
		<td rowspan=14><b>Packet Format</b></td>
		<td colspan=15 rowspan=14><b>7 6 5 4 3 2 1 0 0 0 0 0 0 0 0 1 0 1 0 1 0 1 0 0 1 1 2 Reserved Type[5:0] 3 Payload[7:0] 4 Payload[15:8] 5 Payload[23:16] 6 Payload[31:24] 7 Payload[39:32] 8 Payload[47:40] 9 Payload[55:48] 10 Payload[63:56]</b></td>
	</tr>
	<tr>
		<td></td>
		<td>7</td>
		<td colspan=3>6</td>
		<td>5</td>
		<td colspan=2>4</td>
		<td>3</td>
		<td>2</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>0</td>
		<td>0</td>
		<td colspan=3>0</td>
		<td>0</td>
		<td colspan=2>0</td>
		<td>0</td>
		<td>0</td>
		<td>1</td>
		<td>0</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td colspan=3>1</td>
		<td>0</td>
		<td colspan=2>1</td>
		<td>0</td>
		<td>0</td>
		<td>1</td>
		<td>1</td>
	</tr>
	<tr>
		<td>2</td>
		<td colspan=4>Reserved</td>
		<td colspan=7>Type[5:0]</td>
	</tr>
	<tr>
		<td>3</td>
		<td colspan=11>Payload[7:0]</td>
	</tr>
	<tr>
		<td>4</td>
		<td colspan=11>Payload[15:8]</td>
	</tr>
	<tr>
		<td>5</td>
		<td colspan=11>Payload[23:16]</td>
	</tr>
	<tr>
		<td>6</td>
		<td colspan=11>Payload[31:24]</td>
	</tr>
	<tr>
		<td>7</td>
		<td colspan=11>Payload[39:32]</td>
	</tr>
	<tr>
		<td>8</td>
		<td colspan=11>Payload[47:40]</td>
	</tr>
	<tr>
		<td>9</td>
		<td colspan=11>Payload[55:48]</td>
	</tr>
	<tr>
		<td>10</td>
		<td colspan=11>Payload[63:56]</td>
	</tr>
	<tr>
	</tr>
	<tr>
		<td>Dependencies</td>
		<td colspan=5>IA32_RTIT_CTL.EventEn && TriggerEn && ContextEn</td>
		<td colspan=3>Generation Scenario</td>
		<td colspan=7>Page fault, including those injected on VM entry. VM exit, if “Suppress VMX packets on exit” VMCS exit control is 0.</td>
	</tr>
	<tr>
		<td rowspan=7>Description</td>
		<td colspan=15 rowspan=7>Provides additional data about the event that caused the following CFE. The Payload field is dictated by the Type. Type Payload '000000 Page Fault Linear Address, same as CR2 (PFA) '000001 VMX Exit Qualification (VMXQ) '000010 VMX Exit Reason (VMXR) '000011 - '111111 Reserved EVD packets are never generated in cases where a CFE is not.</td>
	</tr>
	<tr>
		<td colspan=3>Type</td>
		<td colspan=10>Payload</td>
	</tr>
	<tr>
		<td colspan=3>'000000</td>
		<td colspan=10>Page Fault Linear Address, same as CR2 (PFA)</td>
	</tr>
	<tr>
		<td colspan=3>'000001</td>
		<td colspan=10>VMX Exit Qualification (VMXQ)</td>
	</tr>
	<tr>
		<td colspan=3>'000010</td>
		<td colspan=10>VMX Exit Reason (VMXR)</td>
	</tr>
	<tr>
		<td colspan=3>'000011 - '111111</td>
		<td colspan=10>Reserved</td>
	</tr>
	<tr>
	</tr>
	<tr>
		<td>Application</td>
		<td colspan=15>EVD packets bind to the same IP (if any) as the subsequent CFE packet.</td>
	</tr>
</table>


 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
