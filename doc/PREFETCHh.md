<b>PREFETCHh</b> — Prefetch Data Into Caches
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 Bit Mode Support</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>0F 18 /1 PREFETCHT0 m8</td>
		<td>MV/V</td>
		<td></td>
		<td>Move data from m8 closer to the processor using T0 hint.</td>
	</tr>
	<tr>
		<td>0F 18 /2 PREFETCHT1 m8</td>
		<td>MV/V</td>
		<td></td>
		<td>Move data from m8 closer to the processor using T1 hint.</td>
	</tr>
	<tr>
		<td>0F 18 /3 PREFETCHT2 m8</td>
		<td>MV/V</td>
		<td></td>
		<td>Move data from m8 closer to the processor using T2 hint.</td>
	</tr>
	<tr>
		<td>0F 18 /0 PREFETCHNTA m8</td>
		<td>MV/V</td>
		<td></td>
		<td>Move data from m8 closer to the processor using NTA hint.</td>
	</tr>
	<tr>
		<td>0F 18 /7 PREFETCHIT0 m8</td>
		<td>M</td>
		<td>V/I</td>
		<td>Move code from relative address closer to the processor using IT0 hint.</td>
	</tr>
	<tr>
		<td>0F 18 /6 PREFETCHIT1 m8</td>
		<td>M</td>
		<td>V/I</td>
		<td>Move code from relative address closer to the processor using IT1 hint.</td>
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
		<td>M</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

Fetches the line of data or code (instructions’ bytes) from memory that contains the byte specified with the source
operand to a location in the cache hierarchy specified by a locality hint:

 * T0 (temporal data)—prefetch data into all levels of the cache hierarchy.

 * T1 (temporal data with respect to first level cache misses)—prefetch data into level 2 cache and higher.

 * T2 (temporal data with respect to second level cache misses)—prefetch data into level 3 cache and higher, or
an implementation-specific choice.

 * NTA (non-temporal data with respect to all cache levels)—prefetch data into non-temporal cache structure and
into a location close to the processor, minimizing cache pollution.

 * IT0 (temporal code)—prefetch code into all levels of the cache hierarchy.

 * IT1 (temporal code with respect to first level cache misses)—prefetch code into all but the first-level of the
cache hierarchy.

The source operand is a byte memory location. (The locality hints are encoded into the machine level instruction
using bits 3 through 5 of the ModR/M byte.) Some locality hints may prefetch only for RIP-relative memory
addresses; see additional details below. The address to prefetch is NextRIP + 32-bit displacement, where NextRIP
is the first byte of the instruction that follows the prefetch instruction itself.

If the line selected is already present in the cache hierarchy at a level closer to the processor, no data movement
occurs. Prefetches from uncacheable or WC memory are ignored.

The PREFETCHh instruction is merely a hint and does not affect program behavior. If executed, this instruction
moves data closer to the processor in anticipation of future use.

The implementation of prefetch locality hints is implementation-dependent, and can be overloaded or ignored by a
processor implementation. The amount of data or code lines prefetched is also processor implementation-dependent. It will, however, be a minimum of 32 bytes. Additional details of the implementation-dependent locality hints
are described in Section 7.4 of Intel® 64 and IA-32 Architectures Optimization Reference Manual.

It should be noted that processors are free to speculatively fetch and cache data from system memory regions that
are assigned a memory-type that permits speculative reads (that is, the WB, WC, and WT memory types). A
PREFETCHh instruction is considered a hint to this speculative behavior. Because this speculative fetching can occur
at any time and is not tied to instruction execution, a PREFETCHh instruction is not ordered with respect to the
fence instructions (MFENCE, SFENCE, and LFENCE) or locked memory references. A PREFETCHh instruction is also
unordered with respect to CLFLUSH and CLFLUSHOPT instructions, other PREFETCHh instructions, or any other
general instruction. It is ordered with respect to serializing instructions such as CPUID, WRMSR, OUT, and MOV CR.

PREFETCHIT0/1 can be used in 64-bit mode with RIP-relative addressing; they remain NOPs otherwise. For optimal
performance, the addresses used with these instructions should be the starting byte of a real instruction.

PREFETCHIT0/1 instructions are enumerated by CPUID.07H.01H:EDX.PREFETCHI[14].The encodings remain NOPs
in processors that do not enumerate these instructions.

### Operation

```java
FETCH (m8);
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
void _mm_prefetch(char *p, int i)
The argument “*p” gives the address of the byte (and corresponding cache line) to be prefetched. The value “i” gives a constant
(_MM_HINT_T0, _MM_HINT_T1, _MM_HINT_T2, _MM_HINT_NTA, _MM_HINT_IT0, or _MM_HINT_IT1) that specifies the type of
prefetch operation to be performed.
```
### Numeric Exceptions

None.

### Exceptions (All Operating Modes)

<p>#UD
If the LOCK prefix is used.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
