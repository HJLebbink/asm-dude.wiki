# V4FMADDPS - Packed Single-Precision Floating-Point Fused Multiply-Add (4-iteration)

```V4FMADDPS zmm1{k1}{z}, zmm2+3, m128``` [AVX512_4FMAPS] Multiply packed single-precision floating-point values from source register block indicated by zmm2 by values from m128 and accumulate the result in zmm1.

## Description
This instruction computes 4 sequential packed fused single-precision floating-point multiply-add instructions with
a sequentially selected memory operand in each of the four steps. In the above box, the notation of “+3” is used to denote that the instruction accesses 4 source registers based on that operand; sources are consecutive, start in a multiple of 4 boundary, and contain the encoded register operand. This instruction supports memory fault suppression. The entire memory operand is loaded if any of the 16 lowest significant mask bits is set to 1 or if a “no masking” encoding is used.
The tuple type T1_4X implies that 4 32-bit elements (16 bytes) are referenced by the memory operation portion of
this instruction. Rounding is performed at every FMA (fused multiply and add) boundary. Exceptions are also taken sequentially. Pre- and post-computational exceptions of the first FMA take priority over the pre- and post-computational exceptions of the second FMA, etc.

## Operation
src_reg_id is the 5 bit index of the vector register specified in the instruction as the src1 register.
```
define NFMA_PS(kl, vl, dest, k1, msrc, regs_loaded, src_base, posneg):
tmpdest ← dest
// reg[] is an array representing the SIMD register file.
for j ← 0 to regs_loaded-1:
    for i ← 0 to kl-1:
        if k1[i] or *no writemask*:
            if posneg = 0:
                tmpdest.single[i] ← RoundFPControl_MXCSR(tmpdest.single[i] - reg[src_base + j ].single[i] * msrc.single[j])
            else:
                tmpdest.single[i] ← RoundFPControl_MXCSR(tmpdest.single[i] + reg[src_base + j ].single[i] * msrc.single[j])
        else if *zeroing*:
            tmpdest.single[i] ← 0
    dest ← tmpdst
    dest[MAX_VL-1:VL] ← 0

V4FMADDPS and V4FNMADDPS dest{k1}, src1, msrc (AVX512)
kl,vl = (16,512)

regs_loaded ← 4
src_base ← src_reg_id & ~3 // for src1 operand
posneg ← 0 if negative form, 1 otherwise
NFMA_PS(kl, vl, dest, k1, msrc, regs_loaded, src_base, posneg)
```