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

That boils down to 64 float multiplications and 64 float additions (or subtractions).  
For posneg = 0:
```
reg[src_base+0] = [ a0, a1, ..., a15]  
reg[src_base+1] = [ b0, b1, ..., b15]  
reg[src_base+2] = [ c0, c1, ..., c15]  
reg[src_base+3] = [ d0, d1, ..., d15]  

msrc = [m0, m1, m2, m3]  

DEST.f32[0]  -= ((a0  * m0) + (b0  * m1) + (c0  * m2) + (d0  * m3))
DEST.f32[1]  -= ((a1  * m0) + (b1  * m1) + (c1  * m2) + (d1  * m3))
DEST.f32[2]  -= ((a2  * m0) + (b2  * m1) + (c2  * m2) + (d2  * m3))
DEST.f32[3]  -= ((a3  * m0) + (b3  * m1) + (c3  * m2) + (d3  * m3))
DEST.f32[4]  -= ((a4  * m0) + (b4  * m1) + (c4  * m2) + (d4  * m3))
DEST.f32[5]  -= ((a5  * m0) + (b5  * m1) + (c5  * m2) + (d5  * m3))
DEST.f32[6]  -= ((a6  * m0) + (b6  * m1) + (c6  * m2) + (d6  * m3))
DEST.f32[7]  -= ((a7  * m0) + (b7  * m1) + (c7  * m2) + (d7  * m3))
DEST.f32[8]  -= ((a8  * m0) + (b8  * m1) + (c8  * m2) + (d8  * m3))
DEST.f32[9]  -= ((a9  * m0) + (b9  * m1) + (c9  * m2) + (d9  * m3))
DEST.f32[10] -= ((a10 * m0) + (b10 * m1) + (c10 * m2) + (d10 * m3))
DEST.f32[11] -= ((a11 * m0) + (b11 * m1) + (c11 * m2) + (d11 * m3))
DEST.f32[12] -= ((a12 * m0) + (b12 * m1) + (c12 * m2) + (d12 * m3))
DEST.f32[13] -= ((a13 * m0) + (b13 * m1) + (c13 * m2) + (d13 * m3))
DEST.f32[14] -= ((a14 * m0) + (b14 * m1) + (c14 * m2) + (d14 * m3))
DEST.f32[15] -= ((a15 * m0) + (b15 * m1) + (c15 * m2) + (d15 * m3))




