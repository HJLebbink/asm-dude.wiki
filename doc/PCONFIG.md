<b>PCONFIG</b> — Platform Configuration
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>NP 0F 01 C5 PCONFIG</td>
		<td>A</td>
		<td>V/V</td>
		<td>PCONFIG</td>
		<td>This instruction is used to execute functions for configuring platform features.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Tuple</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

The PCONFIG instruction allows software to configure certain platform features. It supports these features with
multiple leaf functions, selecting a leaf function using the value in EAX.

Depending on the leaf function, the registers RBX, RCX, and RDX may be used to provide input information or for
the instruction to report output information. Addresses and operands are 32 bits outside 64-bit mode and are 64
bits in 64-bit mode. The value of CS.D does not affect operand size or address size.

Executions of PCONFIG may fail for platform-specific reasons. An execution reports failure by setting the ZF flag
and loading EAX with a non-zero failure reason; a successful execution clears ZF and EAX.

Each PCONFIG leaf function applies to a specific hardware block called a PCONFIG target. The leaf function is
supported only if the processor supports that target. Each target is associated with a numerical target identifier,
and CPUID leaf 1BH (PCONFIG information) enumerates the identifiers of the supported targets. An attempt to
execute an undefined leaf function, or a leaf function that applies to an unsupported target identifier, results in a
general-protection exception (\#GP).

Leaf Function MKTME_KEY_PROGRAM

PCONFIG leaf function 0 (selected by loading EAX with value 0) is used for key programming for total memory
1
encryption-multi-key (TME-MK). This leaf function is called MKTME_KEY_PROGRAM and it pertains to the TME-MK
target, which has target identifier 1. The leaf function uses the EBX (or RBX) register for additional input informa-tion.

Software uses this leaf function to manage the encryption key associated with a particular key identifier (KeyID).
The leaf function uses a data structure called the TME-MK key programming structure (MKTME_KEY_PRO-GRAM_STRUCT). Software provides the address of the structure (as an offset in the DS segment) in EBX (or RBX).
The format of the structure is given in Table 4-16.

Table 4-16.  MKTME_KEY_PROGRAM_STRUCT Format
<table>
	<tr>
		<td><b>Field</b></td>
		<td><b>Offset (bytes)</b></td>
		<td><b>Size (bytes)</b></td>
		<td><b>Comments</b></td>
	</tr>
	<tr>
		<td>KEYID</td>
		<td>0</td>
		<td>2</td>
		<td>Key Identifier.</td>
	</tr>
	<tr>
		<td>KEYID_CTRL</td>
		<td>2</td>
		<td>4</td>
		<td>KeyID control: 
 *  Bits 7:0: key-programming command (COMMAND) 
 *  Bits 23:8: encryption algorithm (ENC_ALG) 
 *  Bits 31:24: Reserved, must be zero (RSVD)</td>
	</tr>
	<tr>
		<td>Ignored</td>
		<td>6</td>
		<td>58</td>
		<td>Not used.</td>
	</tr>
	<tr>
		<td>KEY_FIELD_1</td>
		<td>64</td>
		<td>64</td>
		<td>Software supplied data key or entropy for data key.</td>
	</tr>
	<tr>
		<td>KEY_FIELD_2</td>
		<td>128</td>
		<td>64</td>
		<td>Software supplied tweak key or entropy for tweak key.</td>
	</tr>
</table>

1. Further details on TME-MK can be found here:
https://software.intel.com/sites/default/files/managed/a5/16/Multi-Key-Total-Memory-Encryption-Spec.pdf
A description of each of the fields in MKTME_KEY_PROGRAM_STRUCT is provided below:

 * KEYID: The key identifier (KeyID) being programmed to the TME-MK engine. This leaf function causes a
general-protection exception (\#GP) if the KeyID is zero. KeyID zero always uses the current behavior
configured for TME (total memory encryption), either to encrypt with platform TME key or to bypass TME
encryption. This leaf function also causes a \#GP if the KeyID exceeds the maximum enumerated
IA32_TME_CAPABILITY.MK_TME_MAX_KEYS[50:36] or configured by the setting of
IA32_TME_ACTIVATE.MK_TME_KEYID_BITS[39:32].

— If IA32_TME_ACTIVATE.MK_TME_KEYID_BITS[35:32] = k, KEYID[15:k] must be zero.

— If the logical processor is outside secure arbitration mode (SEAM; see Chapter 35) and
IA32_TME_ACTIVATE.TDX_RESERVED_KEYID_BITS[39:36] = p > 0, KEYID[k–1:k–p] must also be zero.
(Note that p will never exceed k.)

If either is not true, the leaf function causes \#GP.

 * KEYID_CTRL: The KEYID_CTRL field comprises two sub-fields used by software to control the encryption
performed for the selected KeyID:

— Key-programming command (COMMAND; bits 7:0). This 8-bit field should contain one of the following
values:

 * KEYID_SET_KEY_DIRECT (value 0). With this command, software programs directly the encryption key
to be used for the selected KeyID.

 * KEYID_SET_KEY_RANDOM (value 1). With this command, software has the CPU generate and assign an
encryption key to be used for the selected KeyID using a hardware random-number generator.

If this command is used and there is insufficient entropy for the random-number generator, the leaf
function will fail and report the failure by loading EAX with value 2 (ENTROPY_ERROR).

Because the keys programed by this leaf function are discarded on reset and software cannot read the
programmed keys, the keys programmed with this command are ephemeral.

 * KEYID_CLEAR_KEY (value 2). With this command, software indicates that the selected KeyID should
use the current behavior configured for TME (see above).

 * KEYID_NO_ENCRYPT (value 3). With this command, software indicates that no encryption should be
used for the selected KeyID.

If any other value is used, the leaf function causes a \#GP.

— Encryption algorithm (ENC_ALG, bits 23:8). Bits 63:48 of the IA32_TME_ACTIVATE MSR (MSR index 982H)
indicate which encryption algorithms are supported by the platform. The 16-bit ENC_ALG field should
specify one of the algorithms indicated in IA32_TME_ACTIVATE. This leaf function causes a \#GP if ENC_ALG
does not set exactly one bit or if it sets a bit whose corresponding bit is not set in IA32_TME_AC-TIVATE[63:48].

 * KEY_FIELD_1: Use of this field depends upon selected key-programming command:

— If the direct key-programming command is used (KEYID_SET_KEY_DIRECT), this field carries the software
supplied data key to be used for the KeyID.

— If the random key-programming command is used (KEYID_SET_KEY_RANDOM), this field carries the
software supplied entropy to be mixed in the CPU generated random data key.

— This field is ignored when one of the other key-programming commands is used.

It is software’s responsibility to ensure that the key supplied for the direct key-programming option or the
entropy supplied for the random key-programming option does not result in weak keys. There are no explicit
checks in the instruction to detect or prevent weak keys.

 * KEY_FIELD_2: Use of this field depends upon selected key-programming command:

— If the direct key-programming command is used (KEYID_SET_KEY_DIRECT), this field carries the software
supplied tweak key to be used for the KeyID.

— If the random key-programming command is used (KEYID_SET_KEY_RANDOM), this field carries the
software supplied entropy to be mixed in the CPU generated random tweak key.

— This field is ignored when one of the other key-programming commands is used.
It is software’s responsibility to ensure that the key supplied for the direct key-programming option or the
entropy supplied for the random key-programming option does not result in weak keys. There are no explicit
checks in the instruction to detect or prevent weak keys.

All KeyIDs default to TME behavior (encrypt with TME key or bypass encryption) on activation of TME-MK. Software
can at any point decide to change the key for a KeyID using this leaf function. Changing the key for a KeyID does
not change the state of the TLB caches or memory pipeline. Software is responsible for taking appropriate actions
to ensure correct behavior.

The key table used by TME-MK is shared by all logical processors in a platform. For this reason, execution of the
MKTME_KEY_PROGRAM leaf function must gain exclusive access to the key table before updating it. The leaf function does this by acquiring lock (implemented in the platform) and retaining that lock until the execution
completes. An execution of the leaf function may fail to acquire the lock if it is already in use. In this situation, the
leaf function will load EAX with failure reason 5 (DEVICE_BUSY) indicating that software must retry. When this
happens, the key table is not updated, and software should retry execution of PCONFIG.

Leaf Function TSE_KEY_PROGRAM

PCONFIG leaf function 1(selected by loading EAX with value 1) is used for direct key programming for total storage
encryption (TSE). This leaf function is called TSE_KEY_PROGRAM and it pertains to the TSE target, which has
target identifier 2. The leaf function can be used only in 64-bit mode. It uses the RBX register for additional input
information.

Software uses this leaf function to manage the encryption key associated with a particular key identifier (KeyID).
The leaf function uses a data structure called the TSE key programming structure (TSE_KEY_PROGRAM_-
STRUCT). Software provides the linear address of the structure in RBX. The format of the structure is given in Table
4-17.

Table 4-17.  TSE_KEY_PROGRAM_STRUCT Format
<table>
	<tr>
		<td><b>Field</b></td>
		<td><b>Offset (bytes)</b></td>
		<td><b>Size (bytes)</b></td>
		<td><b>Comments</b></td>
	</tr>
	<tr>
		<td>KEYID</td>
		<td>0</td>
		<td>2</td>
		<td>Key Identifier.</td>
	</tr>
	<tr>
		<td>KEYID_CTRL</td>
		<td>2</td>
		<td>4</td>
		<td>KeyID control: 
 *  Bits 7:0: key-programming command (COMMAND) 
 *  Bits 23:8: encryption algorithm (ENC_ALG) 
 *  Bits 31:24: Reserved, must be zero (RSVD)</td>
	</tr>
	<tr>
		<td>Ignored</td>
		<td>6</td>
		<td>58</td>
		<td>Not used.</td>
	</tr>
	<tr>
		<td>KEY_FIELD_1</td>
		<td>64</td>
		<td>64</td>
		<td>Software supplied data key.</td>
	</tr>
	<tr>
		<td>KEY_FIELD_2</td>
		<td>128</td>
		<td>64</td>
		<td>Software supplied tweak key.</td>
	</tr>
</table>

A description of each of the fields in MKTME_KEY_PROGRAM_STRUCT is provided below:

 * KEYID: The key identifier (KeyID) being programmed to the TSE engine. The leaf function causes a general-protection exception (\#GP) if the KeyID exceeds the maximum enumerated in the TSE_MAX_KEYS field
(bits 50:36) of the IA32_TSE_CAPABILITY MSR (MSR index 9F1H).

 * KEYID_CTRL: The KEYID_CTRL field comprises two sub-fields used by software to control the encryption
performed for the selected KeyID:

— Key-programming command (COMMAND; bits 7:0). This 8-bit field should contain one of the following
values:

 * TSE_SET_KEY_DIRECT (value 0). With this command, software programs directly the encryption key to
be used for the selected KeyID.

 * TSE_NO_ENCRYPT (value 1). With this command, software indicates that no encryption should be used
for the selected KeyID.

If any other value is used, the leaf function causes a \#GP.

— Encryption algorithm (ENC_ALG, bits 23:8). IA32_TSE_CAPABILITY[15:0] indicates which encryption
algorithms are supported by the platform. The 16-bit ENC_ALG field should specify one of the algorithms
indicated in IA32_TSE_CAPABILITY. The leaf function causes a \#GP if ENC_ALG does not set exactly one bit
or if it sets a bit whose corresponding bit is not set in IA32_TSE_CAPABILITY.

 * KEY_FIELD_1: If the direct key-programming command is used (TSE_SET_KEY_DIRECT), this field carries
the software supplied data key to be used for the KeyID. Otherwise, the field is ignored.

 * KEY_FIELD_2: If the direct key-programming command is used (TSE_SET_KEY_DIRECT), this field carries
the software supplied tweak key to be used for the KeyID. Otherwise, the field is ignored.

The TSE key table is shared by all logical processors in a platform. For this reason, execution of this leaf function
must gain exclusive access to the key table before updating it. The leaf function does this by acquiring a lock
(implemented in the platform) and retaining that lock until the execution completes. An execution of the leaf function may fail to acquire the lock if it is already in use. In this situation, the leaf function will load EAX with failure
reason 5 (DEVICE_BUSY). When this happens, the key table is not updated, and software should retry execution of
PCONFIG.

NOTES

Earlier versions of this manual specified that bytes 63:6 of MKTME_KEY_PROGRAM_STRUCT were
reserved and that leaf function MKTME_PROGRAM would cause a \#GP if they were not all zero. This
is not the case. As indicated in Table 4-16, PCONFIG ignores those bytes.
They also specified that leaf function would cause a \#GP if the upper 48 bytes of each of the 64-byte key fields were not all 0. This is not the case. From each of these fields, the leaf function uses
the number of bytes required by the selected encryption algorithm (e.g., 32 bytes for AES-XTS
256) and ignores the upper bytes.
They also specified that the leaf function would complete and report a failure reason in EAX if the
structure specified an incorrect KeyID, and unsupported key-programming command, or an
incorrect selection of an encryption algorithm. This is not the case. As indicated above (and in the
Operation section), those conditions cause \#GP.

Leaf Function TSE_KEY_PROGRAM_WRAPPED

PCONFIG leaf function 2 (selected by loading EAX with value 2) is used for wrapped key programming for total
storage encryption (TSE). This leaf function is called TSE_KEY_PROGRAM_WRAPPED and it pertains to the TSE
target, which has target identifier 2. The leaf function can be used only in 64-bit mode. It uses the RBX and RCX
registers for additional input information.

Software uses this leaf function to manage the encryption key associated with a particular key identifier (KeyID).
The leaf function uses control input provided in RBX. The format of that input is given in Table 4-18.

Table 4-18.  TSE_KEY_PROGRAM_WRAPPED Control Input
<table>
	<tr>
		<td><b>Field</b></td>
		<td><b>Bit Positions</b></td>
		<td><b>Comments</b></td>
	</tr>
	<tr>
		<td>KEYID</td>
		<td>15:0</td>
		<td>Key identifier.</td>
	</tr>
	<tr>
		<td>Reserved</td>
		<td>23:16</td>
		<td>Reserved, must be zero.</td>
	</tr>
	<tr>
		<td>ENC_ALG</td>
		<td>39:24</td>
		<td>Encryption algorithm.</td>
	</tr>
	<tr>
		<td>Ignored</td>
		<td>63:40</td>
		<td>Not used.</td>
	</tr>
</table>

A description of each of the fields in the control input is provided below:

 * KEYID: The key identifier (KeyID) being programmed to the TSE engine. The leaf function causes a general-protection exception (\#GP) if the KeyID exceeds the maximum enumerated in the TSE_MAX_KEYs field
(bits 50:36) of the IA32_TSE_CAPABILITY MSR (MSR index 9F1H).

 * ENC_ALG: The encryption algorithm selected for the KeyID. IA32_TSE_CAPABILITY[15:0] indicates which
encryption algorithms are supported by the platform. The 16-bit ENC_ALG field should specify one of the
algorithms indicated in IA32_TSE_CAPABILITY. The leaf function causes a \#GP if ENC_ALG does not set exactly
one bit or if it sets a bit whose corresponding bit is not set in IA32_TSE_CAPABILITY.

The leaf function also uses a 256-byte data structure called the bind structure. This structure should be the
output of the PBNDKB instruction, subsequently modified by software (see below). Software provides the linear
address of the structure in RCX. The format of the structure is given in Table 4-19.
Table 4-19.  Bind Structure Format
<table>
	<tr>
		<td><b>Field</b></td>
		<td><b>Offset (bytes)</b></td>
		<td><b>Size (bytes)</b></td>
		<td><b>Comments</b></td>
	</tr>
	<tr>
		<td>MAC</td>
		<td>0</td>
		<td>16</td>
		<td>MAC produced by PBNDKB of its input bind structure</td>
	</tr>
	<tr>
		<td>Reserved</td>
		<td>16</td>
		<td>8</td>
		<td>Reserved, must be zero.</td>
	</tr>
	<tr>
		<td>IV</td>
		<td>24</td>
		<td>12</td>
		<td>Initialization vector.</td>
	</tr>
	<tr>
		<td>Reserved</td>
		<td>36</td>
		<td>28</td>
		<td>Reserved, must be zero.</td>
	</tr>
	<tr>
		<td>BTENCDATA</td>
		<td>64</td>
		<td>64</td>
		<td>Encrypted data (data key and tweak key)</td>
	</tr>
	<tr>
		<td>BTDATA</td>
		<td>128</td>
		<td>128</td>
		<td>Additional control and data (not encrypted)</td>
	</tr>
</table>

A description of each of the fields in TSE_BIND_STRUCT is provided below:

 * MAC: A MAC produced by PBNDKB of its input bind structure. The PCONFIG leaf function will recompute the
MAC and confirm that it matches this value.

 * IV: The initialization vector that PBNDKB used for encryption. The PCONFIG leaf function will use this in its
decryption of encrypted data and computation of the MAC.

 * BTENCDATA: Data which had been encrypted by PBNDKB, containing the data and tweak keys to be used by
TSE.

 * BTDATA: Data that was input to PBNDKB that was output without encryption. It has the following format:

— USER_SUPP_CHALLENGE (bytes 31:0): PBNDKB uses a value provided by software in its input bind
structure but writes zero to this field in the output bind structure to be used by PCONFIG. Software should
configure this field with the proper value before executing this PCONFIG leaf function.

— KEY_GENERATION_CTRL (byte 32): PBNDKB uses this value to determine whether to generate random
keys. The PCONFIG leaf function does not use this field.

— The remaining 95 bytes are reserved and must be zero.

The leaf function uses the entire BTDATA field when it computes the MAC.

The leaf function determines a 256-bit wrapping key by computing an HMAC based on SHA-256 using 256-bit
platform-specific key and the USER_SUPP_CHALLENGE in the BTDATA field of the TSE_BIND_STRUCT.

Using the wrapping key, the leaf function uses an AES GCM authenticated decryption function to decrypt BTENC-DATA and compute a MAC. The decryption function uses the following inputs:

 * The 64-byte BTENCDATA from TSE_BIND_STRUCT to be decrypted.

 * The 256-bit wrapping key.

 * The 96-bit IV from TSE_BIND_STRUCT.

 * Additional authenticated data that is the concatenation of bytes 63:16 and bytes 255:128 of the TSE_BIND_-
STRUCT. These 176 bytes will comprise 8 bytes of zeroes, the 12-byte IV, 28 bytes of zeroes, and 128 bytes of
BTDATA of which the upper 95 bytes are zero).

 * The length of the additional authenticated data (176).

The decryption function produces a structure with a 64 bytes of decrypted data and a 16-byte MAC. The decrypted
data comprises a 256-bit data key and a 256-bit tweak key.

If the MAC produced by the decryption function differs from that provided in the TSE_BIND_STRUCT, the leaf function will load EAX with failure reason 7 (UNWRAP_FAILURE). Otherwise, the leaf function will attempt to program
the TSE key table for the selected KeyID with the keys contained in the decrypted data.

The TSE key table is shared by all logical processors in a platform. For this reason, execution of this leaf function
must gain exclusive access to the key table before updating it. The leaf function does this by acquiring a lock
(implemented in the platform) and retaining that lock until the execution completes. An execution of the leaf function may fail to acquire the lock if it is already in use. In this situation, the leaf function will load EAX with failure
reason 5 (DEVICE_BUSY). When this happens, the key table is not updated, and software should retry execution of
PCONFIG.

### Operation

```java
(* #UD if PCONFIG is not enumerated or CPL > 0 *)
IF CPUID.07H.00H:EDX.PCONFIG[18]= 0 OR CPL > 0
    THEN #UD; FI;
(* #GP(0) for an unsupported leaf function *)
IF EAX > 2
    THEN #GP(0); FI;
CASE (EAX)
                (* operation based on selected leaf function *)
    0 (MKTME_KEY_PROGRAM):
    IF CPUID function 1BH does not enumerate support for the TME-MK target (value 1)
        THEN #GP(0); FI;
    (* Confirm that TME-MK is properly enabled by the IA32_TME_ACTIVATE MSR *)
    (* The MSR must be locked, encryption enabled, and a non-zero number of KeyID bits specified *)
    IF IA32_TME_ACTIVATE[0] = 0 OR IA32_TME_ACTIVATE[1] = 0 OR IA32_TME_ACTIVATE[35:32] = 0
            THEN #GP(0); FI;
    IF DS:RBX is not 256-byte aligned
        THEN #GP(0); FI;
    Load TMP_KEY_PROGRAM_STRUCT from 192 bytes at linear address DS:RBX;
    IF TMP_KEY_PROGRAM_STRUCT.KEYID_CTRL sets any reserved bits
        THEN #GP(0); FI;
    (* Check for a valid command *)
    IF TMP_KEY_PROGRAM_STRUCT. KEYID_CTRL.COMMAND > 3
        THEN #GP(0); FI;
    (* Check that the KEYID being operated upon is a valid KEYID *)
    IF TMP_KEY_PROGRAM_STRUCT.KEYID = 0 OR
        TMP_KEY_PROGRAM_STRUCT.KEYID > IA32_TME_CAPABILITY.MK_TME_MAX_KEYS
            THEN #GP(0); FI;
    k ← IA32_TME_ACTIVATE.MK_TME_KEYID_BITS;
    IF TMP_KEY_PROGRAM_STRUCT.KEYID[15:k] != 0
        THEN #GP(0); FI;
    IF not in SEAM AND IA32_TME_ACTIVATE.TDX_RESERVED_KEYID_BITS > 0
        THEN
            p ← IA32_TME_ACTIVATE.TDX_RESERVED_KEYID_BITS;
            IF TMP_KEY_PROGRAM_STRUCT.KEYID[k–1:k–p] != 0
                THEN #GP(0); FI;
    FI;
    (* Check that only one encryption algorithm is requested for the KeyID and it is one of the activated algorithms *)
    IF TMP_KEY_PROGRAM_STRUCT.KEYID_CTRL.ENC_ALG does not set exactly one bit OR
        (TMP_KEY_PROGRAM_STRUCT.KEYID_CTRL.ENC_ALG & IA32_TME_ACTIVATE[63:48]) = 0
            THEN #GP(0); FI:
    Attempt to acquire lock to gain exclusive access to platform key table for TME-MK;
    IF attempt is unsuccessful
        THEN (* PCONFIG failure *)
            RFLAGS.ZF ← 1;
            RAX ← DEVICE_BUSY; (* failure reason 5 *)
```
```java
            GOTO EXIT;
    FI;
    CASE (TMP_KEY_PROGRAM_STRUCT.KEYID_CTRL.COMMAND) OF
        0 (KEYID_SET_KEY_DIRECT):
        Update TME-MK table for TMP_KEY_PROGRAM_STRUCT.KEYID as follows:
            Encrypt with the selected key
            Use the encryption algorithm selected by TMP_KEY_PROGRAM_STRUCT.KEYID_CTRL.ENC_ALG
            (* The number of bytes used by the next two lines depends on selected encryption algorithm *)
            DATA_KEY is TMP_KEY_PROGRAM_STRUCT.KEY_FIELD_1
            TWEAK_KEY is TMP_KEY_PROGRAM_STRUCT.KEY_FIELD_2
        BREAK;
        1 (KEYID_SET_KEY_RANDOM):
        Load TMP_RND_DATA_KEY with a random key using hardware RNG; (* key size depends on selected encryption algorithm *)
        IF there was insufficient entropy
            THEN (* PCONFIG failure *)
                RFLAGS.ZF ← 1;
                RAX ← ENTROPY_ERROR; (* failure reason 2 *)
                Release lock on platform key table;
                GOTO EXIT;
        FI;
        Load TMP_RND_TWEAK_KEY with a random key using hardware RNG; (* key size depends on selected encryption algorithm *)
        IF there was insufficient entropy
            THEN (* PCONFIG failure *)
                RFLAGS.ZF ← 1;
                RAX ← ENTROPY_ERROR; (* failure reason 2 *)
                Release lock on platform key table;
                GOTO EXIT;
        FI;
        (* Combine software-supplied entropy to the data key and tweak key *)
        (* The number of bytes used by the next two lines depends on selected encryption algorithm *)
        TMP_RND_DATA_KEY ← TMP_RND_KEY XOR TMP_KEY_PROGRAM_STRUCT.KEY_FIELD_1;
        TMP_RND_TWEAK_KEY ← TMP_RND_TWEAK_KEY XOR TMP_KEY_PROGRAM_STRUCT.KEY_FIELD_2;
        Update TME-MK table for TMP_KEY_PROGRAM_STRUCT.KEYID as follows:
            Encrypt with the selected key
            Use the encryption algorithm selected by TMP_KEY_PROGRAM_STRUCT.KEYID_CTRL.ENC_ALG
            (* The number of bytes used by the next two lines depends on selected encryption algorithm *)
            DATA_KEY is TMP_RND_DATA_KEY
            TWEAK_KEY is TMP_RND_TWEAK_KEY
        BREAK;
        2 (KEYID_CLEAR_KEY):
        Update TME-MK table for TMP_KEY_PROGRAM_STRUCT.KEYID as follows:
            Encrypt (or not) using the current configuration for TME
            The specified encryption algorithm and key values are not used.
        BREAK;
        3 (KEYID_NO_ENCRYPT):
        Update TME-MK table for TMP_KEY_PROGRAM_STRUCT.KEYID as follows:
            Do not encrypt
            The specified encryption algorithm and key values are not used.
        BREAK;
```
```java
    ESAC;
    Release lock on platform key table for TME-MK;
    1 (TSE_KEY_PROGRAM):
    IF CPUID function 1BH does not enumerate support for the TSE target (value 2)
        THEN #GP(0); FI;
    IF not in 64-bit mode
        THEN #GP(0); FI;
    IF RBX is not 256-byte aligned
        THEN #GP(0); FI;
    Load TMP_KEY_STRUCT from 192 bytes at linear address in RBX;
    IF TMP_KEY_STRUCT.KEYID_CTRL sets any reserved bits
        THEN #GP(0); FI;
    (* Check for a valid command *)
    IF TMP_KEY_STRUCT. KEYID_CTRL.COMMAND > 1
        THEN #GP(0); FI;
    (* Check that the KEYID being operated upon is a valid KEYID *)
    IF TMP_KEY_STRUCT.KEYID > IA32_TSE_CAPABILITY.TSE_MAX_KEYS
        THEN #GP(0); FI;
    (* Check that only one encryption algorithm is requested for the KeyID and it is one of the activated algorithms *)
    IF TMP_KEY_STRUCT.KEYID_CTRL.ENC_ALG does not set exactly one bit OR
        (TMP_KEY_STRUCT.KEYID_CTRL.ENC_ALG & IA32_TSE_CAPABILITY[15:0]) = 0
            THEN #GP(0); FI;
    Attempt to acquire lock to gain exclusive access to platform key table for TSE;
    IF attempt is unsuccessful
        THEN (* PCONFIG failure *)
            RFLAGS.ZF ← 1;
            RAX ← DEVICE_BUSY; (* failure reason 5 *)
            GOTO EXIT;
    FI;
    CASE (TMP_KEY_STRUCT.KEYID_CTRL.COMMAND) OF
        0 (TSE_SET_KEY_DIRECT):
        Update TSE table for TMP_KEY_STRUCT.KEYID as follows:
            Encrypt with the selected key
            Use the encryption algorithm selected by TMP_KEY_STRUCT.KEYID_CTRL.ENC_ALG
            (* The number of bytes used by the next two lines depends on selected encryption algorithm *)
            DATA_KEY is TMP_KEY_STRUCT.KEY_FIELD_1
            TWEAK_KEY is TMP_KEY_STRUCT.KEY_FIELD_2
        BREAK;
        1 (TSE_NO_ENCRYPT):
        Update TSE table for TMP_KEY_STRUCT.KEYID as follows:
            Do not encrypt
            The specified encryption algorithm and key values are not used.
        BREAK;
```
```java
    ESAC;
    Release lock on platform key table for TSE;
    2 (TSE_KEY_PROGRAM_WRAPPED):
    IF CPUID function 1BH does not enumerate support for the TSE target (value 2)
        THEN #GP(0); FI;
    IF not in 64-bit mode OR RBX[23:16] != 0 OR RCX is not 256-byte aligned
        THEN #GP(0); FI;
    (* Check that the KEYID being operated upon is a valid KEYID *)
    IF RBX[15:0] > IA32_TSE_CAPABILITY.TSE_MAX_KEYS
        THEN #GP(0); FI;
    (* Check that only one encryption algorithm is requested for the KeyID and it is one of the activated algorithms *)
    IF RBX[39:24] does not set exactly one bit OR (RBX[39:24] & IA32_TSE_CAPABILITY[15:0]) = 0
        THEN #GP(0); FI;
    Load TMP_BIND_STRUCT from 256 bytes at linear address in RCX;
    (* Check TMP_BIND_STRUCT for illegal values *)
    IF bytes 23:16 and bytes 63:36 of TMP_BIND_STRUCT are not all zero
        THEN #GP(0); FI;
    IF TMP_BIND_STRUCT.BTDATA.KEY_GENERATION_CTRL > 1
        THEN #GP(0); FI;
    IF bytes 128:33 of TMP_BIND_STRUCT.BTDATA are not all zero
        THEN #GP(0); FI;
    (* Compute wrapping key *)
    PLATFORM_KEY ← 256-bit platform-specific key;
    WRAPPING_KEY ← HMAC_SHA256(PLATFORM_KEY, TMP_BIND_STRUCT.BTDATA.USER_SUPP_CHALLENGE);
    (* Compose 176 bytes of additional authenticated data for use by authenticated decryption *)
    AAD ← Concatenation of bytes 63:16 and bytes 255:128 of TMP_BIND_STRUCT;
    DECRYPT_STRUCT ← AES256_GCM_DEC(TMP_BIND_STRUCT.BTENCDATA, WRAPPING_KEY, TMP_BIND_STRUCT.IV, AAD, 176);
    (* Fail if MAC mismatch *)
    IF TMP_BIND_STRUCT.MAC != DECRYPT_STRUCT.MAC
        THEN
            RFLAGS.ZF ← 1;
            RAX ← UNWRAP_FAILURE; (* failure reason 7 *)
            GOTO EXIT;
    FI;
    Attempt to acquire lock to gain exclusive access to platform key table for TSE;
    IF attempt is unsuccessful
        THEN (* PCONFIG failure *)
            RFLAGS.ZF ← 1;
            RAX ← DEVICE_BUSY; (* failure reason 5 *)
            GOTO EXIT;
    FI;
    Update TSE table for RBX[15:0] as follows:
```
```java
        Encrypt with the selected key
        Use the encryption algorithm selected by RBX[39:24]
        (* The number of bytes used by the next two lines depends on selected encryption algorithm *)
        DATA_KEY is DECRYPT_STRUCT.DEC_DATA.KEY_FIELD_1
        TWEAK_KEY is DECRYPT_STRUCT.DEC_DATA.KEY_FIELD_2
    Release lock on platform key table for TSE;
ESAC;
RAX ← 0;
RFLAGS.ZF ← 0;
EXIT:
RFLAGS.CF ← 0;
RFLAGS.PF ← 0;
RFLAGS.AF ← 0;
RFLAGS.OF ← 0;
RFLAGS.SF ← 0;
```
### Protected Mode Exceptions

<p>#GP(0)
If input value in EAX encodes an unsupported leaf function.
If a memory operand effective address is outside the relevant segment limit.
MKTME_KEY_PROGRAM leaf function:
If CPUID function 1BH does not enumerate support for the TME-MK target (value 1).
If IA32_TME_ACTIVATE MSR is not locked.
If hardware encryption and TME-MK capability are not enabled in IA32_TME_ACTIVATE MSR.
If the memory operand is not 256B aligned.
If any of the reserved bits in the KEYID_CTRL field of the MKTME_KEY_PROGRAM_STRUCT are
set or that field indicates an unsupported KeyID, key-programming command, or encryption
algorithm.
TSE_KEY_PROGRAM leaf function:
The TSE_KEY_PROGRAM leaf function is not supported in protected mode.
TSE_KEY_PROGRAM_WRAPPED leaf function:
The TSE_KEY_PROGRAM_WRAPPED leaf function is not supported in protected mode.
<p>#PF(fault-code)
If a page fault occurs in accessing memory operands.
<p>#UD
If any of the LOCK/REP/Operand Size/VEX prefixes are used.
If current privilege level is not 0.
If CPUID.07H.00H:EDX.PCONFIG[18] = 0

### Real-Address Mode Exceptions

<p>#GP
If input value in EAX encodes an unsupported leaf function.
MKTME_KEY_PROGRAM leaf function:
If CPUID function 1BH does not enumerate support for the TME-MK target (value 1).
If IA32_TME_ACTIVATE MSR is not locked.
If hardware encryption and TME-MK capability are not enabled in IA32_TME_ACTIVATE MSR.
If a memory operand is not 256B aligned.
If any of the reserved bits in the KEYID_CTRL field of the MKTME_KEY_PROGRAM_STRUCT are
set or that field indicates an unsupported KeyID, key-programming command, or encryption
algorithm.
TSE_KEY_PROGRAM leaf function:
The TSE_KEY_PROGRAM leaf function is not supported in protected mode.
TSE_KEY_PROGRAM_WRAPPED leaf function:
The TSE_KEY_PROGRAM_WRAPPED leaf function is not supported in protected mode.
<p>#UD
If any of the LOCK/REP/Operand Size/VEX prefixes are used.
If current privilege level is not 0.
If CPUID.07H.00H:EDX.PCONFIG[18] = 0

### Virtual-8086 Mode Exceptions

<p>#UD
PCONFIG instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

Same exceptions as in protected mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If input value in EAX encodes an unsupported leaf function.
If a memory operand is non-canonical form.
MKTME_KEY_PROGRAM leaf function:
If CPUID function 1BH does not enumerate support for the TME-MK target (value 1).
If IA32_TME_ACTIVATE MSR is not locked.
If hardware encryption and TME-MK capability are not enabled in IA32_TME_ACTIVATE MSR.
If a memory operand is not 256B aligned.
If any of the reserved bits in the KEYID_CTRL field of the MKTME_KEY_PROGRAM_STRUCT are
set or that field indicates an unsupported KeyID, key-programming command, or encryption
algorithm.
TSE_KEY_PROGRAM leaf function:
IF CPUID function 1BH does not enumerate support for the TSE target (value 2).
If RBX is not 256-byte aligned.
If any of the reserved bits in the KEYID_CTRL field of the TMP_KEY_STRUCT are set or that
field indicates an unsupported KeyID, key-programming command, or encryption algorithm.
TSE_KEY_PROGRAM_WRAPPED leaf function:
IF CPUID function 1BH does not enumerate support for the TSE target (value 2).
If RCX is not 256-byte aligned.
If any of the reserved bits in RBX are set or that register indicates an unsupported KeyID or
encryption algorithm.
If any of the reserved bytes in the TSE_BIND_STRUCT are set (including bytes in BTDATA).
<p>#PF(fault-code)
If a page fault occurs in accessing memory operands.
<p>#UD
If any of the LOCK/REP/Operand Size/VEX prefixes are used.
If the current privilege level is not 0.
If CPUID.07H.00H:EDX.PCONFIG[18] = 0.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
