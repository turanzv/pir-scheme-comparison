# PIR Scheme Profiles: Detailed Breakdowns

This document provides detailed per-scheme breakdowns as a companion to the main [Single-Server PIR Scheme Comparison](pir-comparison.md). The main document focuses on cross-scheme analysis and tradeoff profiles; this document provides construction details, cryptographic assumptions, and preprocessing models for each scheme. All performance visualizations are available in the `figures/` directory.

---

## YPIR

**Year:** 2024
**Authors:** Samir Jordan Menon, David J. Wu

### Construction

YPIR applies LWE-to-RLWE packing using the Chen-Dai-Kim-Song transformation to the DoublePIR structure. The key innovation is eliminating the hint download phase required by DoublePIR by packing the response into a compact RLWE representation. The database is represented as a matrix D ∈ Z_p^(ℓ1 × ℓ2), and queries specify a row-column pair (i,j).

### Cryptographic Assumptions

- **RLWE (Ring Learning with Errors)** for the packing and response encoding
- **LWE (Learning with Errors)** for the baseline SimplePIR/DoublePIR components
- Security level: 128-bit

### Server Model

Single-server architecture. The server performs two PIR levels (DoublePIR structure) followed by a packing step that converts the intermediate LWE response into a compact RLWE ciphertext. Server computation is highly optimized with NTT-based precomputation.

### Preprocessing

- **Model:** Silent server-side preprocessing (no offline communication)
- **Type:** Server computes structured matrix transformations before queries arrive
- **Reusability:** Database-independent; preprocessing is reusable across queries
- **Cost:** Preprocessing throughput of 46-48 MB/s/core (10-15x faster than SimplePIR/DoublePIR baseline)

### Key Innovation

LWE-to-RLWE packing eliminates the offline hint download that DoublePIR requires. DoublePIR clients must download a large hint (scaling with √N); YPIR clients receive a compact RLWE response with constant size. This achieves silent preprocessing while maintaining throughput near SimplePIR levels (97% of SimplePIR throughput).

### Performance Highlights

- **Throughput:** 11,878 MB/s at 8 GB (1-bit entries), 12,390 MB/s at 32 GB
- **Latency:** 687 ms at 8 GB, 2.64 s at 32 GB
- **Communication:** 1,548 KB total at 8 GB (1,536 KB query, 12 KB response)
- **Efficiency:** Up to 83% of memory bandwidth utilization

![YPIR performance profile across metrics](figures/static/profile_ypir_light.svg)

### Strengths

- Highest throughput of any scheme at all database sizes tested
- Lowest server response time
- Silent preprocessing (no offline communication)
- Cross-client batching support (k queries processed in single scan)

### Weaknesses

- Only benchmarked for 1-bit entries (see SimpleYPIR for larger entry sizes)
- Higher communication overhead than schemes optimized for low communication (Respire, InsPIRe median configs)
- Moderate key material size (larger than InsPIRe)

---

## SimpleYPIR

**Year:** 2025 (benchmarked in InsPIRe paper)
**Context:** YPIR's packing applied to single-level SimplePIR

### Construction

SimpleYPIR applies YPIR's LWE-to-RLWE packing to a single-level SimplePIR structure rather than DoublePIR. This extends the YPIR family to arbitrary entry sizes (1-bit to 32 KB tested). The packing step eliminates SimplePIR's client hint download (SimplePIR requires 121-724 MB offline hint; SimpleYPIR eliminates this).

### Cryptographic Assumptions

Same as YPIR:
- **RLWE** for packing and response
- **LWE** for SimplePIR base layer
- Security level: 128-bit

### Server Model

Single-server with single-level PIR structure (simpler than YPIR's DoublePIR). Server performs SimplePIR computation followed by YPIR's packing step.

### Preprocessing

- **Model:** Silent server-side preprocessing (identical to YPIR)
- **Reusability:** Database-independent
- **Key material:** 462 KB upload keys (same as YPIR)

### Key Innovation

Extends YPIR's silent preprocessing to single-level structure for arbitrary entry sizes. Trades off YPIR's throughput advantage (single-level is slower than DoublePIR for small entries) for broader entry size support.

### Performance Highlights

At 8 GB database:
- **Throughput:** 4,420 MB/s (across 1-bit, 64B, 32KB entries)
- **Latency:** 1,850 ms
- **Communication:** 892 KB total (448 KB query, 444 KB response)
- Roughly 2.7x slower than YPIR but with 42% lower communication

![SimpleYPIR is shown alongside YPIR in cross-scheme comparisons](figures/static/scaling_throughput_32kb_light.svg)

### Strengths

- Extends YPIR's silent preprocessing to arbitrary entry sizes
- Uniform performance across entry sizes (1-bit to 32KB)
- Lower communication than YPIR (42% reduction)

### Weaknesses

- 2.7x lower throughput than YPIR (tradeoff for single-level structure)
- Still higher communication than InsPIRe or Respire

---

## Respire

**Year:** 2024
**Authors:** Alexander Burton, Samir Jordan Menon, David J. Wu

### Construction

Respire builds on Spiral with subring embedding and ring switching for query and response compression. The database is represented as a hypercube with 1+ν2+ν3 dimensions, and multiple records are packed into single RLWE encodings using subring embedding. The scheme applies dimension reduction to compress both queries and responses.

### Cryptographic Assumptions

- **RLWE (Ring Learning with Errors)**
- Security level: 128-bit

### Server Model

Single-server with multi-dimensional hypercube database representation. Server computation involves dimension reduction operations and ring switching for response compression.

### Preprocessing

- **Model:** Client-side key upload + server-side database packing
- **Offline communication:** Client uploads 3.9-11.3 MB reusable public parameters (query key)
- **Type:** Client uploads key once; server packs database records into ring elements with NTT transformation
- **Reusability:** Key is database-independent and reusable across queries; server packing is database-dependent
- **Cost:** 16.8 s for 256 MB database, 569 s for 8 GB database

### Key Innovation

Query compression (3.9x reduction vs. Spiral) and response packing (10x reduction vs. Spiral) using ring switching and subring embedding. Leverages small subrings to achieve near-number-theoretic communication efficiency while maintaining lattice-based security.

### Performance Highlights

- **Throughput:** 393 MB/s at 8 GB (256-byte records)
- **Latency:** 20.84 s at 8 GB
- **Communication:** 16.8 KB total at 8 GB (14.8 KB query, 2 KB response) — lowest of any scheme
- **Offline communication:** 3.9 MB one-time key upload (reusable)
- 4.5x smaller total communication than Spiral, 40x smaller than SimplePIR

![Respire performance profile across metrics](figures/static/profile_respire_light.svg)

### Strengths

- Lowest total online communication of any scheme (16.8 KB at 8 GB)
- Optimized specifically for small records (256-byte entries)
- Reusable client key across queries
- Communication efficiency comparable to number-theoretic PIR schemes

### Weaknesses

- 30x lower throughput than YPIR (393 MB/s vs. 11,878 MB/s at 8 GB)
- Requires offline client key upload (not silent preprocessing)
- Limited to small record sizes (256-byte optimal)
- Server-side database packing is database-dependent (must repack on DB updates)

---

## WhisPIR

**Year:** 2024
**Authors:** Leo de Castro, Kevin Lewi, G. Edward Suh

### Construction

WhisPIR uses BGV homomorphic encryption with optimized index expansion. The scheme employs a non-compact BGV variant with a single rotation key (rather than multiple keys as in SealPIR/OnionPIR). The database is split into chunks, with the chunk count adjustable to control communication-computation tradeoff.

### Cryptographic Assumptions

- **BGV homomorphic encryption**
- **RLWE (Ring Learning with Errors)**
- Security level: 128-bit

### Server Model

Single-server, fully stateless. The server maintains no persistent state between queries; all computation is performed on-demand for each query. No preprocessing phase exists.

### Preprocessing

- **Model:** NONE — fully stateless design
- **Client state:** None (ephemeral clients)
- **Server state:** None (fully stateless)
- **Offline communication:** None

This is WhisPIR's defining feature: it is the only scheme in this comparison with no preprocessing phase, no persistent state, and no offline communication. This makes it uniquely suitable for ephemeral-client scenarios or environments where preprocessing is infeasible.

### Key Innovation

Optimized index expansion algorithm for single rotation key setting combined with non-compact BGV variant. The index expansion is more efficient than SealPIR/OnionPIR while using only a single rotation key. The stateless design eliminates all preprocessing overhead.

### Performance Highlights

**Note:** WhisPIR data is approximate (extracted from graphs in the paper).

- **Latency:** ~20 s at 32 GB (1-bit entries, approximate)
- **Communication:** Lower total communication than Spiral for <120 queries at 1 GB; significantly lower than SimplePIR (no large client digest)
- **Computation:** Faster than Spiral for all database sizes; faster than HintlessPIR for small entries (≤256B)
- **Hardware:** Benchmarked on consumer hardware (Intel Core i7 @ 2.5 GHz), not server-grade

![WhisPIR performance profile across metrics](figures/static/profile_whispir_light.svg)

### Strengths

- Fully stateless (no preprocessing, no persistent client or server state)
- Suitable for ephemeral clients
- Low communication for entries ≤256 bytes
- Tunable communication-computation tradeoff via chunking parameter
- No offline phase required

### Weaknesses

- All benchmark data is approximate (graph-based, not tabular)
- Benchmarked on consumer hardware (i7 @ 2.5 GHz), making direct performance comparisons difficult
- Lower throughput than YPIR/InsPIRe/HintlessPIR
- Performance degrades for large entries (32 KB) compared to HintlessPIR

---

## HintlessPIR

**Year:** 2023
**Authors:** Baiyu Li, Daniele Micciancio, Mariana Raykova, Mark Schultz-Wu

### Construction

HintlessPIR uses homomorphic encryption with composable preprocessing, based on SimplePIR. The key insight is outsourcing hint computation to the server rather than requiring clients to download hints (as in DoublePIR). The scheme introduces LinPIR, a matrix-vector multiplication protocol, as a primitive.

### Cryptographic Assumptions

- **RLWE (Ring Learning with Errors)**
- **LWE (Learning with Errors)** for LWEPIR component
- Security level: 128-bit

### Server Model

Single-server with database represented as a matrix for homomorphic matrix-vector multiplication. Server computation is highly parallelizable with simple SIMD-friendly memory access patterns. Multi-threaded performance: up to 20.53 GB/s (four threads) at 8 GB.

### Preprocessing

- **Model:** Server preprocessing (database-independent)
- **Type:** Server computes reusable rotation generation (102 ms one-time cost, database-size-independent)
- **Offline communication:** None
- **Reusability:** Preprocessing is database-independent and reusable across queries and database updates
- **Client preprocessing:** None (hintless)

### Key Innovation

Homomorphic encryption with composable preprocessing outsources hint-related computation to the server using RLWE. This eliminates SimplePIR's client preprocessing requirement while avoiding DoublePIR's large hint download. The database-independent preprocessing model is particularly valuable for frequently-updated databases.

### Performance Highlights

- **Throughput:** 5,018 MB/s at 8 GB (1-bit, single-threaded), up to 20.53 GB/s (four-threaded)
- **Latency:** 1,620 ms at 8 GB (1-bit)
- **Communication:** 3.2 MB total at 8 GB (1.4 MB query, 1.7 MB response)
- **Client recovery time:** 51 ms at 1 GB, 145 ms at 8 GB
- **Preprocessing:** Database-independent rotation generation (102 ms one-time)

![HintlessPIR performance profile across metrics](figures/static/profile_hintlesspir_light.svg)

### Strengths

- Balanced tradeoff profile (sits between YPIR's throughput and Respire's communication)
- Database-independent preprocessing (reusable across DB updates)
- Highly parallelizable (SIMD-friendly, GPU-compatible)
- Cross-client batch query support
- Lower communication than YPIR without requiring client key uploads

### Weaknesses

- 2x lower throughput than YPIR (5,018 MB/s vs. 11,878 MB/s at 8 GB)
- Higher communication than Respire or InsPIRe median configs
- Four-core speedup only ~3.2x (parallel efficiency could be higher)

---

## InsPIRe Family

**Year:** 2025
**Authors:** Rasoul Akhavan Mahdavi, Sarvar Patel, Joon Young Seo, Kevin Yeo

The InsPIRe paper presents three construction variants, all based on the InspiRING ring packing algorithm. InspiRING packs LWE ciphertexts into RLWE using only 2 key-switching matrices (compared to log(d) matrices in Chen-Dai-Kim-Song packing used by YPIR). This reduces key material size by 5x and noise growth by 5 bits compared to CDKS.

### Shared Characteristics (All Variants)

**Cryptographic Assumptions:**
- **RLWE (Ring Learning with Errors)**
- **LWE (Learning with Errors)**
- **Circular security assumption** for key-switching matrices
- Security level: 128-bit

**Preprocessing:**
- **Model:** Silent server-side preprocessing (no offline communication)
- **Type:** Server-side computation only
- **Reusability:** Database-independent; preprocessing is reusable across queries
- **Cost:** Varies by configuration; ranges from 43 s to 787 s depending on database size, entry size, and parameter `t`

**Server Model:**
- Single-server architecture
- Database represented as matrix D ∈ Z_q^(td×N/t) where `t` is the interpolation degree parameter
- Supports both single-client and multi-client batch queries

**Key Innovation (Shared):**
InspiRING ring packing algorithm uses the trace function and two Galois generators, requiring only 2 key-switching matrices. This yields:
- 5x smaller cryptographic keys than YPIR
- 84% smaller keys than CDKS packing
- 5 bits less noise growth (33.4 vs 38.5 bit noise)

---

### InsPIRe0

**Construction:** PIR from ring packing (DoublePIR structure)

InsPIRe0 applies InspiRING ring packing to the DoublePIR structure, analogous to how YPIR applies CDKS packing to DoublePIR. This variant is optimized for small entries only and uses 2 key-switching matrices (vs. YPIR's log(d) matrices).

**Record Size Support:** Small entries only (1-bit tested)

**Performance Highlights (8 GB, 1-bit):**
- **Throughput:** 10,060 MB/s
- **Latency:** 810 ms
- **Communication:** 1,060 KB total (1,024 KB query, 36 KB response)
- **Preprocessing:** 43 s

![InsPIRe0 performance profile](figures/static/profile_inspire0_light.svg)

**Tradeoff Profile:** Balanced (similar to HintlessPIR)

InsPIRe0 achieves 2x higher throughput than HintlessPIR (10,060 MB/s vs. 5,018 MB/s) with 67% lower communication (1,060 KB vs. 3,174 KB) at 8 GB. It is the second-highest-throughput scheme after YPIR for 1-bit entries.

**Strengths:**
- Second-highest throughput after YPIR (10,060 MB/s at 8 GB)
- 35% lower communication than YPIR
- 5x smaller key material than YPIR
- Silent preprocessing with no offline communication

**Weaknesses:**
- Limited to small entries only (does not generalize to arbitrary entry sizes)
- Lower throughput than YPIR (85% of YPIR's throughput at 8 GB)

---

### InsPIRe

**Construction:** PIR from ring packing + homomorphic polynomial evaluation

InsPIRe combines InspiRING ring packing with homomorphic polynomial evaluation to support arbitrary entry sizes (1-bit to large records). The interpolation degree parameter `t` controls a communication-computation tradeoff: higher `t` reduces communication but increases preprocessing time and query processing cost.

**Record Size Support:** Arbitrary (1-bit to 32 KB tested)

**Tradeoff Profile:** Configurable — ranges from low-communication (median configs) to high-throughput (best configs)

**Configuration Space:**

InsPIRe supports multiple parameter configurations. The main comparison document presents two representative configurations:

- **Best configuration:** Maximizes throughput
  - At 8 GB, 1-bit: 7,150 MB/s, 907 KB communication
  - At 8 GB, 32KB: 8,050 MB/s, 1,972 KB communication

- **Median configuration:** Middle configuration in parameter sweep
  - At 8 GB, 1-bit: 4,440 MB/s, 277 KB communication
  - At 8 GB, 32KB: 4,260 MB/s, 404 KB communication

Individual configuration details are available in the InsPIRe tradeoff figures in `figures/static/inspire_tradeoff_*.svg`. These figures show the full configuration space per (database size, entry size) pair.

**Performance Highlights (8 GB):**

*1-bit entries:*
- Best config: 7,150 MB/s, 1.15 s latency, 907 KB communication
- Median config: 4,440 MB/s, 1.85 s latency, 277 KB communication

*32KB entries:*
- Best config: 8,050 MB/s, 1.02 s latency, 1,972 KB communication
- Median config: 4,260 MB/s, 1.92 s latency, 404 KB communication

![InsPIRe performance profile (median config)](figures/static/profile_inspire_light.svg)

**Strengths:**
- Configurable communication-throughput tradeoff (user can select position on Pareto frontier)
- Best configs match or exceed YPIR throughput for 32KB entries
- Median configs achieve 50-80% lower communication than YPIR with 40-50% lower throughput
- Arbitrary entry size support (1-bit to large records)
- 5x smaller key material than YPIR

**Weaknesses:**
- Configuration selection requires understanding tradeoff space (parameter tuning needed)
- Median configs have lower throughput than YPIR or HintlessPIR
- Preprocessing time increases with higher `t` (tradeoff for lower communication)

---

### InsPIRe(2)

**Construction:** PIR from double ring packing (two-level packing)

InsPIRe(2) uses two-level InspiRING ring packing, optimized for small to medium entries. The double-packing structure provides similar configurability to InsPIRe with slightly different tradeoff curves depending on entry size.

**Record Size Support:** Small to medium entries (1-bit and 64B tested)

**Tradeoff Profile:** Configurable — similar to InsPIRe, ranges from low-communication to high-throughput

**Performance Highlights (8 GB):**

*1-bit entries:*
- Best config: 7,320 MB/s, 1.12 s latency, 992 KB communication
- Median config: 6,110 MB/s, 1.34 s latency, 628 KB communication

*64B entries:*
- Best config: 8,050 MB/s, 1.02 s latency, 1,972 KB communication
- Median config: 6,110 MB/s, 1.34 s latency, 628 KB communication

![InsPIRe(2) performance profile (median config)](figures/static/profile_inspire2_light.svg)

**Strengths:**
- Similar configurability to InsPIRe
- Median configs achieve higher throughput than InsPIRe median (6,110 MB/s vs. 4,440 MB/s at 8 GB, 1-bit)
- Best configs match InsPIRe(2) for 64B entries (8,050 MB/s)
- Two-level packing structure may be advantageous for certain entry size ranges

**Weaknesses:**
- Limited entry size range tested (no 32KB benchmarks)
- Slightly higher communication than InsPIRe median configs for equivalent throughput
- Configuration selection complexity (same as InsPIRe)

---

## Summary

The schemes present genuinely different tradeoff profiles:

- **YPIR / SimpleYPIR:** High-throughput family, leading response time and throughput
- **InsPIRe family:** Configurable tradeoff space spanning high-throughput to low-communication
- **HintlessPIR:** Balanced profile with database-independent preprocessing
- **Respire:** Lowest communication, optimized for small records, at cost of throughput
- **WhisPIR:** Uniquely stateless, no preprocessing, suitable for ephemeral clients

For cross-scheme performance analysis and tradeoff comparisons, see the main [PIR Scheme Comparison](pir-comparison.md) document. All figures referenced in both documents are available in the `figures/static/` and `figures/interactive/` directories.
