# Numerical methods for a real-time, GPU-accelerated (WebGPU/WebGL2) galaxy-formation simulator

Notes compiled 2026-12-10. Evidence tags used on every cited line:

- **[V]** = page fetched and read this session.
- **[S]** = taken from a web-search result summary this session; the page itself was not opened.
- **[R]** = recalled from the primary source (standard, well-known result); link given but NOT re-fetched this session. Treat formulas tagged [R] as "check against the paper before shipping".

All performance sizing that is not attributed to a source is my own estimate and is placed under "Inferences", never under "Cited Findings".

---

## 1. Gravity solvers (direct, PM, P3M, TreePM, Barnes-Hut/LBVH, FMM, AMR/multigrid, nested "zoom" PM) and GPU scatter/deposit

### Takeaway
For a single developer in the browser, the best cost/benefit is **particle-mesh with FFT on several nested, zero-padded ("isolated") grids centred on the target galaxy** (optionally + a short-range pair/tree correction later); a single 512-cell periodic grid over a cosmological box cannot resolve a disc, which is the most likely numerical reason the current attempt shows no spiral arms. In 2D, note that the `-1/k^2` Poisson kernel gives *2D (logarithmic, 1/r-force) gravity*; a thin disc embedded in 3D needs the kernel `-2*pi*G/|k|` instead.

### Cited Findings

**Particle-mesh (PM) pipeline and formulas**
- PM cost is O(n_grid ln n_grid) for the FFT plus O(N) for interpolation; it "implicitly assumes periodic boundaries"; its weakness is "poor resolution for inhomogeneous systems" (needs n_grid^3 >> N); isolated systems can use James' method or nested grids. [V] — [Dehnen & Read 2011, arXiv:1105.1082](https://ar5iv.labs.arxiv.org/html/1105.1082)
- GADGET-2 PM recipe: CIC mass assignment; Fourier Green's function `-4*pi*G/k^2`; deconvolve the CIC window by dividing **twice** by `sinc^2(kx L/2Ng) sinc^2(ky L/2Ng) sinc^2(kz L/2Ng)` (once for assignment, once for force interpolation); potential differenced with the 4-point stencil `dphi/dx = (1/dx) * ( (2/3)[phi(i+1)-phi(i-1)] - (1/12)[phi(i+2)-phi(i-2)] )`; forces interpolated back with CIC. [V] — [Springel 2005, GADGET-2, astro-ph/0505010](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- A working WebGPU 2D PM gravity notebook exists (Ricky Reusser): CIC deposit to 4 cells with bilinear weights, 2D FFT, "solve by simple division" in Fourier space with the k=0 mode zeroed, spectral gradient (multiply by wavevector) and inverse FFTs for the two force components, same bilinear kernel for force gather ("This symmetry is important for momentum conservation"), leapfrog, periodic boundaries; grid softens forces below the cell scale. No grid size / fps numbers recoverable from the page. Source code: `github.com/rreusser/notebooks/tree/main/src/notebooks/particle-mesh-gravity`. [V] — [rreusser, Particle-Mesh Gravity in WebGPU](https://rreusser.github.io/notebooks/particle-mesh-gravity)
- Razor-thin disc in 3D: a plane-wave surface density has potential `Psi = -2*pi*G*Sigma/k` (k = |k|), i.e. in Fourier space `Psi_hat = -2*pi*G*Sigma_hat/|k|`. [S] — [arXiv:2507.16615, "The gravitational potential of spiral perturbations I. The 2D (razor-thin) case"](https://arxiv.org/pdf/2507.16615); FFT implementations for 2D razor-thin discs are standard (Johansen et al. 2007 supplementary method; Idefix spectral solver). [S] — [arXiv:1207.4677](https://arxiv.org/pdf/1207.4677), [arXiv:2603.23317](https://arxiv.org/pdf/2603.23317)

**Isolated (non-periodic) boundaries**
- Hockney–Eastwood: free-space convolution by FFT is obtained by zero-padding the density, doubling the grid in each dimension; cost ~ (2N)^d. James (1977) showed zero-padding is equivalent to a convolution with image charges on the grid boundary; James' method uses boundary correction masses to cut memory/CPU. Vico–Greengard–Ferrando is a newer, more accurate spectral free-space alternative for smooth sources. [S] — [arXiv:2405.02603](https://arxiv.org/html/2405.02603v2), [arXiv:2103.08531](https://arxiv.org/pdf/2103.08531), [arXiv:1905.06654 (OPAL)](https://arxiv.org/pdf/1905.06654)
- GADGET-2 implements a two-level PM for zoom runs, where the high-resolution mesh needs zero padding and a stored Green's function. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)

**TreePM / P3M force split**
- GADGET-2 split: `phi_k^long = phi_k * exp(-k^2 r_s^2)`; short-range real-space potential `phi_short(x) = -G * sum_i (m_i/r_i) * erfc(r_i/(2 r_s))`; typical `r_s = 1.25` mesh cells; short-range force "drops to about 1% of its Newtonian value for r ≈ 4.5 r_s" so the tree walk/pair sum is cut at `R_cut = 4.5 r_s` (≈5.6 cells). [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- GADGET-2 reports the TreePM short-range tree walk at "about 21000 forces/sec/processor" (2005 CPU, 384^3 mesh) and says pure tree codes are typically 4–10x slower for such cosmological runs. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- Long-range (PM) kicks can be applied on a longer step than short-range kicks: `U(dt) = K_lr(dt/2) [K_sr(dt/2m) D(dt/m) K_sr(dt/2m)]^m K_lr(dt/2)`. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- Hybrids listed by Dehnen & Read: P3M (PM + direct summation), TreePM (PM + tree), multigrid with FFT on the coarsest grid. [V] — [Dehnen & Read 2011](https://ar5iv.labs.arxiv.org/html/1105.1082)

**Tree codes, FMM, GPU forms**
- Barnes–Hut: O(N log N); a cell of size w at distance r is opened when `theta * r <= w` (accepted as a single multipole when w/r < theta), 0 < theta ≤ 1; one-sided interactions break Newton's third law (momentum not exactly conserved); collisionless codes need only ~1e-3 relative force accuracy so low-order expansions suffice. FMM: O(N), "about 10x faster than the tree code for N ≳ 1e6", mutual interactions conserve momentum, but more complex and harder to parallelise. [V] — [Dehnen & Read 2011](https://ar5iv.labs.arxiv.org/html/1105.1082)
- GADGET-2 relative opening criterion: open node unless `(G M / r^2) (l/r)^2 <= alpha |a|` (|a| from previous step), plus safeguard `|r_k - c_k| <= 0.6 l`. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- Tree leaves holding ~1e2–1e3 particles summed directly ("buckets") suit GPUs; FMM gives O(1) per particle with O(p^3) memory; hybrid FFT-PM + FMM short range is used in production. [V] — [Angulo & Hahn 2022, Living Reviews, arXiv:2112.05165 §5.4](https://ar5iv.labs.arxiv.org/html/2112.05165)
- Bonsai (tree build + traversal entirely on GPU, sparse octree via Morton sort): ~2.8 million particles/s on a GTX 480 at theta = 0.75; >20x faster than tuned CPU tree code; ~1 GB GPU memory per 5 million particles. Octgrav (predecessor) took ~1 s per force evaluation for 1e6 particles at theta ≈ 0.5. [S] — [Bédorf, Gaburov & Portegies Zwart 2012, arXiv:1204.2280](https://arxiv.org/pdf/1204.2280)
- GraphWaGu implements Barnes–Hut in WebGPU compute shaders (for graph layout, not gravity) — the closest existing WGSL Barnes–Hut code found. [S] — [harp-lab/GraphWaGu](https://github.com/harp-lab/GraphWaGu). No WebGPU Barnes–Hut *galaxy* code and no WebGPU Karras-LBVH repo was found; WGSL radix sorts exist: `webgpu-radix-sort` (npm, 4-way WGSL radix sort) and `wgpu_sort` (Rust/wgpu port of Fuchsia's Vulkan radix sort). [S] — [npm webgpu-radix-sort](https://npmjs.com/package/webgpu-radix-sort/v/1.0.0), [KeKsBoTer/wgpu_sort](https://github.com/KeKsBoTer/wgpu_sort)
- LBVH/parallel radix-tree construction (each internal node built independently from sorted Morton codes, O(N) fully parallel): Karras 2012. [R] — [Karras, HPG 2012](https://research.nvidia.com/publication/2012-06_maximizing-parallelism-construction-bvhs-octrees-and-k-d-trees)
- Direct summation on GPU: the classic CUDA all-pairs kernel ran N = 16,384 at ~38 fps on a GeForce 8800 GTX (~1e10 pair interactions/s, 2007). [R] — [Nyland, Harris & Prins, GPU Gems 3 ch. 31](https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-31-fast-n-body-simulation-cuda)
- A browser tool page claims all-pairs N-body with tiled shared-memory reaches 65K–262K bodies in WebGPU versus ~16K in WebGL2 (unbenchmarked claim). [S] — [vislupus nbody-simulation](https://vislupus.github.io/ai-generated-web-tools/nbody-simulation)

**AMR / multigrid**
- Multigrid is theoretically O(n_grid); with adaptive meshes it resembles a shallow octree; "not significantly more efficient in practice for N-body work"; softening becomes grid-dependent (binding-energy fluctuations); asynchronous stepping breaks Hamiltonian/time symmetry. [V] — [Dehnen & Read 2011](https://ar5iv.labs.arxiv.org/html/1105.1082)
- A 2026 paper on multigrid PM gravity reports up to a 2x reduction in total GPU time at fixed final mesh size. [S] — [arXiv:2607.10983](https://arxiv.org/pdf/2607.10983)
- Reference AMR/nested-grid codes: RAMSES (Teyssier 2002) [R] — [astro-ph/0111367](https://arxiv.org/abs/astro-ph/0111367); ENZO [R] — [arXiv:1307.2265](https://arxiv.org/abs/1307.2265); GAMER-2 (GPU AMR) [R] — [arXiv:1712.07070](https://arxiv.org/abs/1712.07070); SUPERBOX (PM with nested high-resolution sub-grids following each galaxy) [R] — [Fellhauer et al. 2000, astro-ph/0007226](https://arxiv.org/abs/astro-ph/0007226)

**Scatter / deposit on the GPU**
- WGSL `atomicAdd` exists only for 32-bit integers, so float scatter is done with fixed-point: store integers and decode by a constant (e.g. 1e-7); used for MLS-MPM P2G in `webgpu-ocean`, technique taken from EA's PB-MPM WebGPU code. [V] — [matsuoka-601/webgpu-ocean](https://github.com/matsuoka-601/webgpu-ocean)
- luma.gl's MLS-MPM docs say signed fixed-point integer atomics make accumulation order-independent (deterministic mass/momentum sums), with velocity bounded (`maxVelocity`) to keep the signed atomics in range. [S] — [luma.gl MLS-MPM docs](https://luma.gl/docs/api-reference/experimental/mls-mpm-fluid-simulation)
- Alternative: additive blending of point sprites into a float render target. In WebGPU, blending on `r32float/rg32float/rgba32float` requires the optional `float32-blendable` feature. [V] — [MDN GPUSupportedFeatures](https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedFeatures)
- Alternative: sort/bin particles by cell (counting sort, Hoetzlein 2014 "Fast Fixed-Radius Nearest Neighbors") and gather; this is what webgpu-ocean's SPH mode uses for neighbour search. [V] — [matsuoka-601/webgpu-ocean](https://github.com/matsuoka-601/webgpu-ocean)

### Inferences

**Why the current 2D, 512-cell, 1M-particle approach cannot make arms (numerical reasons).**
- PM force resolution is ~1.5–2 cells. Swing-amplified arms live near the Toomre critical wavelength `lambda_crit = 4*pi^2*G*Sigma/kappa^2` (≈6 kpc for Milky-Way solar-neighbourhood numbers Sigma≈50 Msun/pc^2, kappa≈37 km/s/kpc — my arithmetic). Softening multiplies the disc's self-gravity response by `exp(-k*eps)` (2D Fourier transform of the Plummer kernel `1/sqrt(r^2+eps^2)` is `2*pi*exp(-k*eps)/k`), so you need `eps << lambda_crit/(2*pi)` ≈ 1 kpc, i.e. cells ≲ 0.2–0.3 kpc and ≥ ~100–250 cells across a 30–60 kpc disc. A 512-cell grid spanning a cosmological patch of even 10 Mpc has ~20 kpc cells — two orders of magnitude too coarse. Each "galaxy" is a few cells wide: it can only ever be a blob.
- With `-1/k^2` in 2D the code integrates 2D gravity (force ∝ 1/r between point masses = infinite parallel rods). That is a self-consistent toy universe (it even gives flat rotation curves around a point mass), but it is not thin-disc gravity; structure growth rates, Toomre criterion and swing parameters all differ. Choose deliberately: (a) "2D universe" with `-2*pi*G_2D/k^2` everywhere, or (b) "thin sheet in 3D" with `Phi_k = -2*pi*G*Sigma_k*exp(-|k|*eps)/|k|` (preferred for realistic-looking discs; needs isolated/zero-padded FFT per nested level since the periodic sheet has no well-defined cosmological background).
- Fix = **nested PM**: L levels of the same N^d grid, each 1/2 or 1/4 the size of its parent, all centred on the tracked galaxy. Seven 2x refinements (or four 4x refinements) take a 10 Mpc box down to ~40–80 kpc with ~0.15–0.3 kpc cells at N = 256–512. In 2D that is a handful of small FFT pairs per step — cheap. Recipe per level: deposit particles inside the level (CIC/TSC), multiply the FFT of the density by the precomputed FFT of the level's *band-limited* kernel, inverse FFT, gather. Use a Gaussian TreePM-style split so levels do not double count: level-l kernel in Fourier space = `G_hat(k) * [exp(-k^2 r_{s,l}^2) - exp(-k^2 r_{s,l-1}^2)]` with `r_{s,l} = 1.25` cells of level l (finest level: first exponential → 1; coarsest, periodic level: drop the second term). Because the level-l band is negligible beyond ~4.5 r_{s,l-1} (≈5.6 parent cells = 11 child cells at ratio 2, 22 at ratio 4), the kernel is compact: a guard band of that width (e.g. 448 active + 64 guard cells in a 512 grid) is enough to kill periodic wrap-around, so full 2N zero-padding is needed only for a stand-alone isolated solve with the untruncated kernel (e.g. the isolated-disc unit test). This is GADGET-2's two-level PM generalised to many levels; it needs no tree at all. Known weakness: a particle near a level's edge gets the level-l band only from sources inside that level (same limitation as one-way AMR interfaces), so keep the target galaxy well inside the finest box.
- When to add a short-range solver: only if you need force resolution below ~1.5 cells of the finest grid (dense bulges, star clusters). A P3M pair-sum over the 3^d neighbouring cells of a sorted cell list is simple in WGSL but its cost grows as (particles per cell)^2 in clustered regions; with nested grids the finest cells stay sparsely occupied, which is exactly why nesting is preferable to P3M for a real-time code.
- Barnes–Hut/LBVH in WGSL is feasible (radix sort → Karras radix tree → bottom-up multipoles via atomics counters → stackless rope traversal; WGSL has no recursion) but is 3–5 compute stages with data-dependent loops and poor coherence; scaling Bonsai's 2.8M particles/s (GTX 480, 2012 CUDA) by ~10x for a modern mid-range card and derating for WebGPU suggests roughly 1e6 particles at ~10–20 force evaluations/s — below PM throughput and far more code. Recommend only as a native (wgpu/CUDA) stretch goal.
- Direct summation: useful only as a correctness oracle (≤ ~1e4 particles) or for a few thousand massive "tracer" bodies.
- FMM, moving-mesh gravity, full AMR with multigrid: not recommended for one developer in WGSL.

**Deposit choice.** WebGPU: fixed-point `atomicAdd` on a `array<atomic<u32>>` storage buffer is the most portable (core feature, no blending precision issues). Pick the scale so that (max plausible mass in a cell) x scale < 2^32; e.g. weight quantised to 12 bits leaves 2^20 particle-masses per cell. Convert to f32 in a resolve pass. Cheap variance reduction: TSC (27 cells in 3D, 9 in 2D) instead of CIC (8 / 4 cells) reduces grid-scale noise and force anisotropy at ~2–3x the deposit cost (TSC weights per axis: `3/4 - s^2` for |s| < 1/2, `(3/2 - |s|)^2 / 2` for 1/2 ≤ |s| < 3/2, s in cell units; deconvolve with sinc^3 per axis instead of sinc^2). WebGL2: additive-blend point rasterisation into RGBA32F (needs `EXT_color_buffer_float` + `EXT_float_blend`) is the only scatter primitive; half-float targets lose mass once a cell holds more than ~2^11 units.

**Order-of-magnitude step costs (my bandwidth-based estimates, NOT measured):** a radix-2 complex FFT touches the whole grid once per stage; forward+inverse = 2·d·log2(N) stages.
| Grid | complex f32 size | stages (fwd+inv) | memory traffic/step | est. time mid-range discrete (~200 GB/s) | est. time integrated (~40 GB/s) |
|---|---|---|---|---|---|
| 512^2 | 2 MiB | 36 | ~0.15 GB | <1 ms | ~4 ms |
| 1024^2 | 8 MiB | 40 | ~0.64 GB | ~3 ms | ~16 ms |
| 2048^2 | 32 MiB | 44 | ~2.8 GB | ~14 ms | ~70 ms |
| 64^3 | 2 MiB | 36 | ~0.15 GB | <1 ms | ~4 ms |
| 128^3 | 16 MiB | 42 | ~1.4 GB | ~7 ms | ~35 ms |
| 256^3 | 128 MiB | 48 | ~12.9 GB | ~65 ms | not viable |
Radix-4 stages, real-to-complex transforms and FD gradients (1 inverse FFT instead of d) cut these by 2–3x; a spectral gradient instead adds (d-1) more inverse transforms. Full zero-padding multiplies sizes by 2^d (needed only for untruncated isolated kernels; nested band-limited levels need just a guard band). Multiply by the number of nested levels solved per substep.

### Gaps
- No measured timings for 2D/3D FFT Poisson solves in browser WebGPU were found; the table above is an estimate.
- No public WebGPU TreePM, Barnes–Hut gravity or Karras-LBVH gravity implementation was found; GraphWaGu (graph layout) was not opened to assess reusability.
- Bonsai/GPU Gems numbers are from 2007–2012 hardware; I found no like-for-like modern consumer-GPU benchmark.
- The nested band-limited PM recipe above is my synthesis of GADGET-2's two-level PM and SUPERBOX; I did not find a reference implementation with >2 levels on GPU.

---

## 2. FFT on the GPU in the browser, grid sizes, and alternatives

### Takeaway
There is no canonical WebGPU FFT library for 2D/3D grids; expect to write a ~150-line Stockham radix-2/4 compute-shader FFT yourself (reference shader code exists). 2D grids up to 2048^2 and 3D grids up to 128^3 (256^3 on strong discrete GPUs, memory-limited by the default 128 MiB binding size) are realistic; 512^3 is not.

### Cited Findings
- `wgsl-fft` (Rust/wgpu crate): Stockham autosort radix-4/2 FFT in WGSL compute shaders with ping-pong buffers, all log2(N) stages in one dispatch, Bluestein for arbitrary sizes; WGSL kernels readable in `src/shaders.rs`; README lists 1D latencies of ~0.107 ms (1,024 points) and ~0.128 ms (4,096 points) on a GTX 1070, Vulkan backend, native release build (not browser). [S] — [docs.rs/wgsl-fft](https://docs.rs/crate/wgsl-fft/latest/source/README.md)
- `webgpu-fft` (AICL-Lab/gpu-fft, TypeScript, MIT): WebGPU 1D FFT/RFFT with a 65,536-point maximum; 3D FFT and WASM fallback only "on the roadmap". [S] — [AICL-Lab/gpu-fft](https://github.com/AICL-Lab/gpu-fft)
- luma.gl has an experimental `GPUFFT2D` (out-of-place 2D complex FFT on WebGPU) used by a spectral-ocean example; no timings seen. [S] — [luma.gl gpu-fft2d](https://luma.gl/next/docs/api-reference/experimental/gpu-primitives/gpu-fft2d)
- Reusser's WebGPU PM-gravity notebook contains a working 2D FFT + Fourier Poisson solve in WGSL. [V] — [rreusser notebook](https://rreusser.github.io/notebooks/particle-mesh-gravity)
- WebGPU default limits relevant to grids: `maxStorageBufferBindingSize` = 134,217,728 bytes (128 MiB), `maxBufferSize` = 268,435,456 bytes (256 MiB), `maxTextureDimension2D` = 8192, `maxTextureDimension3D` = 2048, `maxStorageBuffersPerShaderStage` = 8, `maxStorageTexturesPerShaderStage` = 4; higher values must be requested via `requiredLimits` and depend on the adapter. [V] — [MDN GPUSupportedLimits](https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedLimits)
- Isolated boundaries: zero-pad doubling (Hockney–Eastwood), James' boundary-charge method, Vico–Greengard (see §1). [S] — [arXiv:2405.02603](https://arxiv.org/html/2405.02603v2)
- Huré (2005): for razor-thin discs the "classical FFT method" has lower precision/convergence order than density-splitting methods that avoid the singular kernel. [S] — [astro-ph/0501185](https://arxiv.org/abs/astro-ph/0501185)

### Inferences
- A complex f32 256^3 field is exactly 256^3 x 8 B = 134,217,728 B = the default `maxStorageBufferBindingSize`; you need two (ping-pong) plus density, so 256^3 fits within default limits only one field per buffer (ping-pong pair + density = ≥3 buffers of 64–128 MiB), and 512^3 (1 GiB per complex field) is out of reach for portable WebGPU. 128^3 (16 MiB per complex field; 128 MiB if fully zero-padded to 256^3) is the practical 3D level size.
- Use f32 everywhere in the solve. f16 (11-bit mantissa) is inadequate for densities spanning >1e3 and for accumulating many particles; keep f16 only for display buffers.
- FFT layout tips: store complex as `vec2<f32>` in a storage buffer; do one compute pass per stage (or radix-4 for half the passes) with the stage index in a uniform; precompute twiddles in a small buffer; 3D = apply the 1D pass along x, y, z. Use pre-created bind groups for the ping-pong so each step is a fixed command list (dispatch overhead matters in WebGPU, see §8).
- Spectral gradient (multiply by `i*k`) is exact but costs d inverse FFTs; the 4-point finite-difference stencil costs one inverse FFT and one cheap stencil pass and is what GADGET-2 uses — prefer FD in 3D, spectral in 2D.
- Multigrid (V-cycles with red-black Gauss–Seidel or damped Jacobi, warm-started from the previous step's potential, 1–2 cycles/step) is the natural choice if you want Dirichlet boundaries taken from a parent grid (RAMSES-style nesting) or non-power-of-two grids; it needs only stencil passes (works in WebGL2 fragment shaders too). Plain Jacobi/SOR without the multigrid hierarchy converges far too slowly for gravity's long wavelengths and is not recommended.
- Convolution with truncated kernels on a mip pyramid ("pyramid/multi-level convolution") is the cheapest FFT-free approximation and is effectively a grid tree code; acceptable for visuals, but the nested band-limited FFT in §1 gives the same hierarchy with controlled error.
- For the 2D sheet-in-3D case, the softened real-space kernel `-G/sqrt(r^2+eps^2)` sampled on the zero-padded 2N grid and FFT'd once at start-up avoids the singular-kernel accuracy problem noted by Huré.

### Gaps
- No published browser timings for 2D 1024^2 or 3D 128^3/256^3 FFTs were found.
- Did not verify whether any WebGL2 FFT library (e.g. rreusser's `glsl-fft`) is still maintained.
- Whether typical integrated GPUs grant `maxStorageBufferBindingSize` above 128 MiB in each browser was not confirmed.

---

## 3. Softening, two-body relaxation, discreteness noise and particle numbers

### Takeaway
Use a compact (spline) softening kernel, set epsilon by the mean-field criterion (a few x R/sqrt(N)) but keep it well below the disc scale height and Toomre wavelength, and budget **>~1e6 disc particles per galaxy** if arms are to survive for Gyr; with ~3e5 the arms heat the disc and fade.

### Cited Findings
- Two-body relaxation time: `t_relax ≈ N/(8 ln Lambda) * t_dyn`, `t_dyn ≈ (G rho)^(-1/2)`; softening reduces artificial relaxation only by about a factor of 2. [V] — [Dehnen & Read 2011](https://ar5iv.labs.arxiv.org/html/1105.1082)
- Plummer softening `Phi = -G sum mu_i / sqrt(r^2 + eps^2)` has kernel density `eta ∝ (xi^2+1)^(-5/2)` whose slow decay makes the force bias grow faster than eps^2; recommended kernels have finite support (exact Newtonian force beyond the kernel) or decay steeper than xi^-5. Force error = bias^2 (∝ eps^4) + variance (∝ 1/(N eps)); optimal `eps_opt ∝ N^(-1/5)`. Minimum to suppress large-angle deflections `eps_2body ~ G mu / sigma^2`; mean-field criterion `eps_min ~ R/sqrt(N)`; Power et al. (2003) suggest `eps ~ 4 eps_min` for cosmological haloes. [V] — [Dehnen & Read 2011](https://ar5iv.labs.arxiv.org/html/1105.1082)
- GADGET-2 spline softening: `W(r, h = 2.8 eps)` cubic spline, giving the same central potential `-Gm/eps` as a Plummer sphere of size eps; cosmological tests used a comoving softening of 1/35 of the mean interparticle spacing. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- Adaptive softening: `eps_ij^2 = (eps_i^2 + eps_j^2)/2` with `eps_i^3 rho_i` constant, needs correction terms for energy conservation (Price & Monaghan). [V] — [Dehnen & Read 2011](https://ar5iv.labs.arxiv.org/html/1105.1082)
- Fujii et al. (2011), 3D N-body pure stellar discs: with 3e6 particles multi-arm spirals survive >10 Gyr (self-regulation: arms raise Toomre Q, heating rate ∝ amplitude^2); with 3e5 particles arms grow faster early, Q rises rapidly and arms become faint within several Gyr. [V] — [arXiv:1006.1228](https://arxiv.org/abs/1006.1228)
- Sellwood (1989, as reported in the Dawes review) found spiral amplitudes in global disc simulations to be roughly independent of N rather than declining as N^-1/2; Sellwood (2012) argues spiral activity in cool N-body discs exceeds swing-amplified shot noise alone. [S] — [Dawes Review 4, arXiv:1407.5062](https://arxiv.org/pdf/1407.5062), [Sellwood 2012, arXiv:1203.0444](https://arxiv.org/pdf/1203.0444)
- Reusser's WebGPU PM notebook explicitly discusses the Jeans length and shot noise as the seeds/limits of structure in a 2D PM run. [V] — [rreusser notebook](https://rreusser.github.io/notebooks/particle-mesh-gravity)

### Inferences
- In PM the grid *is* the softening (≈1.5–2 cells, anisotropic unless deconvolved/TSC); any explicit softening smaller than that is ineffective. Design the finest nested level so 2 cells ≲ disc scale height target (~0.2–0.4 kpc for a Milky-Way-like disc) — in 2D the same number acts as the fictitious disc thickness `eps` in `exp(-k eps)`.
- Too-large softening does not just blur: it removes the instability. Growth of wavelength lambda is suppressed by `exp(-2 pi eps/lambda)`; keep `eps ≲ lambda_crit/20`.
- Noise budget for a zoom: Poisson noise in the disc seeds swing amplification (fine, arms appear spontaneously) but (i) too few particles → strong early arms → rapid heating → featureless hot disc (Fujii result), (ii) massive dark-matter particles crossing the disc heat it; keep `m_DM/m_star ≲ ~5–10` inside the zoom region and never let low-resolution (heavy) particles enter the disc. A dissipative gas component that keeps forming cold stars is the physical way to keep Q low and arms alive, which makes the gas scheme (§6) as important as N.
- 2D razor-thin sheets relax much faster than 3D systems (classic Rybicki 1972 result: relaxation time ~ crossing time without softening), so in a 2D version softening/thickness of ≳ the mean interparticle spacing in the disc is mandatory. (Recalled; not re-verified this session.)
- Practical target: ≥1–2e6 star+gas particles in the target disc, ≥1e6 dark-matter particles in its halo; total 3–4e6 including coarse surroundings (see §5).

### Gaps
- No study was found that quantifies the minimum N for long-lived arms specifically for *2D PM* discs with gas; the Fujii numbers are for 3D tree-code stellar discs.
- The Rybicki/Sellwood 2D-relaxation statement and the DM-particle disc-heating criterion are recalled, not re-sourced.

---

## 4. Time integration: KDK leapfrog, comoving equations, timestep criteria, global vs block steps

### Takeaway
Use kick-drift-kick leapfrog with a single global step (optionally a longer step for the long-range/coarse-level PM kicks); in comoving coordinates only the kick and drift prefactors change. A global step limited by a particle-Courant condition on the finest grid is acceptable and far simpler on a GPU than block timesteps.

### Cited Findings
- Comoving leapfrog (GADGET-2): canonical momentum `p = a^2 m dx/dt`; drift `x += (p/m) * ∫ dt/a^2`; kick `p += f * ∫ dt/a`, where `f = -m ∇_x phi` and `phi` solves the comoving Poisson equation for the density contrast; KDK `U(dt) = K(dt/2) D(dt) K(dt/2)`. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- KDK is preferred over DKD (synchronised force evaluations with block steps); leapfrog is symplectic only for fixed steps; variable/block steps break symplecticity and time symmetry. Timestep criteria: `dt_i = eta sqrt(|Phi_i|)/|a_i|`; `dt_i = eta sqrt(eps/|a_i|)` ("really only defined on dimensional grounds"); `dt_i = eta sqrt(r_i^3/(G M(r_i)))`. [V] — [Dehnen & Read 2011](https://ar5iv.labs.arxiv.org/html/1105.1082)
- SPH Courant step: `dt_i = C_courant h_i / max_j(c_i + c_j - 3 w_ij)`. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- FastPM: a pure-PM solver with *modified kick and drift factors* that enforce the correct Zel'dovich (1LPT) growth on large scales; halo mass function/power-spectrum benchmarks at z = 0 are "very similar" with N_s = 10 steps and force-mesh factor B = 2 versus N_s = 40, B = 3 (10x cheaper); stochasticity stays low even at 5 steps. [V] — [Feng et al. 2016, arXiv:1603.00476](https://arxiv.org/abs/1603.00476)
- PM-code "a as time variable" form (Klypin & Holtzman PM code): `dp/da = -F(a) ∇phi`, `dx/da = F(a) p/a^2`, `∇^2 phi = (3 Omega_m / 2a) delta`, `F(a) = [ (Omega_m + Omega_k a + Omega_L a^3)/a ]^(-1/2)`, lengths in cells, time in 1/H0. [R] — [Klypin & Holtzman 1997, astro-ph/9712217](https://arxiv.org/pdf/astro-ph/9712217)
- Super-comoving variables (used by RAMSES) recast comoving gas+gravity equations into nearly the non-cosmological form for gamma = 5/3. [R] — [Martel & Shapiro 1998, astro-ph/9710119](https://arxiv.org/abs/astro-ph/9710119)

### Inferences
- LCDM background: `H(a) = H0 sqrt(Omega_m a^-3 + Omega_k a^-2 + Omega_L)`; kick factor `∫ da/(a^2 H)`, drift factor `∫ da/(a^3 H)` — tabulate on the CPU per step (two 1-D integrals) and pass as uniforms; nothing else in the shaders changes. Linear growth `D(a) ∝ H(a) ∫_0^a da'/(a' H(a'))^3`.
- Stepping plan: (i) linear/early phase z = 50 → ~5: ~20–40 steps uniform in a or ln a with FastPM-style factors (visually this is the "cosmic web assembles" fast-forward); (ii) galaxy phase: switch the UI clock to physical time and use `dt = min( C * dx_fine / v_max , eta * sqrt(eps/|a|_max) )` with C ≈ 0.3–0.5 (particles must not cross more than ~half a finest cell per step; also the gas CFL), eta ≈ 0.2–0.3 (recalled typical). With 100 pc cells and 300 km/s (≈307 pc/Myr) this gives dt ≈ 0.1–0.15 Myr → ~1e5 steps per 13 Gyr; at 4–8 substeps per 60-fps frame the full history plays in ~3.5–7 minutes.
- Global step vs block steps: block steps save work only when a small fraction of particles need short steps; on a GPU the active-set compaction, per-rung force validity and deposit of partially-drifted particles add complexity and break the fixed command list. The cheap 90% solution is GADGET's operator split: coarse nested levels (long range) are solved every m-th substep, the finest 1–2 levels every substep.
- Comoving → physical handover: once the target halo has turned around (z ≲ 2), comoving softening should be frozen in physical units (standard practice); with nested grids that means the finest level box stops expanding in comoving terms and tracks a fixed physical size.

### Gaps
- GADGET-2's exact `dt = sqrt(2 eta eps/|a|)` criterion and its typical eta ≈ 0.025 were not found in the fetched excerpt (recalled only).
- FastPM's explicit modified kick/drift expressions were not extracted (abstract only).

---

## 5. Cosmological initial conditions in the browser

### Takeaway
A Gaussian random field with an Eisenstein–Hu (or BBKS) spectrum plus Zel'dovich (ideally 2LPT) displacements is two or three FFTs and can reuse the simulator's own Poisson solver; a single Hoffman–Ribak constraint (or simply recentering on the highest smoothed peak) puts a Milky-Way-mass halo at the centre, and nested multi-mass particle loads provide the zoom.

### Cited Findings
- Zel'dovich approximation: `x(q) = q - ∇∇^-2 delta`, `v(q) = ∇∇^-2 theta`; backscaling `delta(k; z_start) = [D+(z_start)/D+(z_target)] delta(k; z_target)` is "the traditional way". [V] — [Angulo & Hahn 2022 §6](https://ar5iv.labs.arxiv.org/html/2112.05165)
- 2LPT: `Psi2 = ∇phi2`, `phi2 = -(3/14) ∇^-2 [ phi1,ii phi1,jj - phi1,ij phi1,ij ]`; 3LPT adds a transverse part. [V] — [Angulo & Hahn 2022 §6](https://ar5iv.labs.arxiv.org/html/2112.05165)
- Starting redshift: first-order ICs need `z_start ≳ 100` and leave transients; early starts trade truncation error for larger discreteness/numerical error; higher-order LPT allows later starts. [V] — [Angulo & Hahn 2022 §6](https://ar5iv.labs.arxiv.org/html/2112.05165). With 3LPT, truncation errors are suppressed enough to start "as late as z = 12" and the recommendation is to start as late as possible. [S] — [Michaux et al. 2021, MNRAS 500, 663](https://ui.adsabs.harvard.edu/abs/2021MNRAS.500..663M/abstract)
- Pre-initial particle loads: Poisson sampling is too noisy/unstable; Bravais lattices are stable but anisotropic; glasses, quaquaversal tilings and CCVTs are more isotropic, with k^4 large-scale power. [V] — [Angulo & Hahn 2022 §6](https://ar5iv.labs.arxiv.org/html/2112.05165)
- Gaussian field generation: discrete Fourier sum with fundamental `k0 = 2 pi/L`, Nyquist `k_Ny = k0 N/2`; boxes ≳ 300 Mpc/h are typical for representative z = 0 volumes; "fixed-amplitude + paired" fields cut cosmic variance; N-GenIC draws reproducible Fourier modes, MUSIC draws real-space white noise per subcube with coarse-to-fine seeding, Panphasia uses an octree basis. [V] — [Angulo & Hahn 2022 §6.3](https://ar5iv.labs.arxiv.org/html/2112.05165)
- Constrained realisations (Hoffman–Ribak): add `P(k) H_i(k) xi_ij^-1 (c_j_target - c_j)` to the unconstrained field, where c_j are kernel-weighted linear functionals of the field and xi_ij their covariance. Zoom ICs: nested grids with refined noise (MUSIC, ZInCo); GENET-IC supports only first-order LPT. [V] — [Angulo & Hahn 2022 §6](https://ar5iv.labs.arxiv.org/html/2112.05165); original method [R] — [Hoffman & Ribak 1991](https://ui.adsabs.harvard.edu/abs/1991ApJ...380L...5H); MUSIC [R] — [Hahn & Abel 2011, arXiv:1103.6031](https://arxiv.org/abs/1103.6031)
- monofonIC (MUSIC2): single-resolution, MPI-parallel, 1/2/3LPT, pre-IC modules for Bravais lattices and glass. [S] — [ASCL entry](https://ui.adsabs.harvard.edu/abs/2020ascl.soft08024H/abstract)
- Transfer functions: Eisenstein & Hu fitting formulae [R] — [astro-ph/9709112](https://arxiv.org/abs/astro-ph/9709112); BBKS [R] — [Bardeen et al. 1986](https://ui.adsabs.harvard.edu/abs/1986ApJ...304...15B); Boltzmann codes CAMB [R] — [camb.info](https://camb.info) and CLASS [R] — [github.com/lesgourg/class_public](https://github.com/lesgourg/class_public)
- A small Python cosmological PM code implementing exactly this pipeline (Gaussian random field → Zel'dovich → CIC → FFT Poisson → leapfrog, LCDM): `grkooij/Cosmological-Particle-Mesh-Simulation`. [S] — [GitHub](https://github.com/grkooij/Cosmological-Particle-Mesh-Simulation). PySCo (Python/Numba PM, 512^3 particles in ~1 CPU-hour on a laptop). [S] — [arXiv:2410.20501](https://www.arxiv.org/abs/2410.20501)

### Inferences
**Concrete in-browser recipe (all formulas [R] unless shown above; verify once against a CAMB spectrum):**
1. Power spectrum `P(k) = A k^n_s T(k)^2`, normalised so `sigma_8^2 = (1/2 pi^2) ∫ k^2 P(k) W^2(8k) dk`, `W(x) = 3(sin x - x cos x)/x^3`.
   - BBKS: `T = ln(1+2.34q)/(2.34q) * [1 + 3.89q + (16.1q)^2 + (5.46q)^3 + (6.71q)^4]^(-1/4)`, `q = k/(Gamma h Mpc^-1)`, `Gamma = Omega_m h exp(-Omega_b (1 + sqrt(2h)/Omega_m))`.
   - Eisenstein–Hu "no-wiggle": `T = L0/(L0 + C0 q^2)`, `L0 = ln(2e + 1.8q)`, `C0 = 14.2 + 731/(1 + 62.5q)`, `q = k Theta^2/(Gamma_eff)` (k in Mpc^-1, Theta = T_CMB/2.7 K), `Gamma_eff = Omega_m h [alpha + (1-alpha)/(1 + (0.43 k s)^4)]`, `s = 44.5 ln(9.83/(Omega_m h^2)) / sqrt(1 + 10 (Omega_b h^2)^(3/4))` Mpc, `alpha = 1 - 0.328 ln(431 Omega_m h^2) Omega_b/Omega_m + 0.38 ln(22.3 Omega_m h^2) (Omega_b/Omega_m)^2`. Either is ~20 lines of JS; BAO wiggles are irrelevant visually.
2. White noise: one N(0,1) per cell from a hashed integer PRNG (seeded, so universes are shareable by seed), FFT, multiply by `sqrt(P(k)/V_cell-normalisation)`; check by measuring sigma_8 of the result rather than trusting the DFT convention.
3. Displacements **reuse the PM solver**: by `x = q - ∇∇^-2 delta`, the Zel'dovich displacement is the PM "force" computed for a mesh loaded with delta instead of deposited mass (up to constants). So ICs cost one Poisson solve; 2LPT costs the second-derivative fields (extra inverse FFTs) plus one more Poisson solve. Velocities: `v_pec = a H f D psi`, `f ≈ Omega_m(a)^0.55`; 2LPT growth `D2 ≈ -(3/7) D1^2`, `f2 ≈ 2 Omega_m(a)^(6/11)`.
4. Start at z ≈ 50 with 2LPT (or z ≈ 100 with pure Zel'dovich); with only 20–40 PM steps to z ~ 5 the PM time-stepping error dominates anyway.
5. Pre-initial load: a perfect lattice looks artificial on screen and imprints grid axes. Options: (a) glass made on the fly by running the PM solver with the sign of G reversed and velocity damping for a few dozen steps (White 1994 method) — free given the solver; (b) tile a small precomputed glass/blue-noise block. Either is recommended over jittered grids (Poisson noise seeds spurious clumps).
6. Target halo: Lagrangian radius of 1e12 Msun is `R_L = (3M/4 pi rho_m)^(1/3)` ≈ 1.8 comoving Mpc (my arithmetic for Omega_m = 0.31, h = 0.68), so a periodic parent box of ~10–25 Mpc is the practical minimum (it is NOT a fair cosmological sample, but supplies the tidal field that spins the halo up). Cheapest centring: smooth the field with a Gaussian of R ≈ R_L, find the maximum, cyclically shift the periodic box so it sits at the centre. Controlled version: one-constraint Hoffman–Ribak, `delta_c(k) = delta(k) + [P(k) W_R(k)/sigma_R^2] (nu*sigma_R - delta_R(0))` with `sigma_R^2 = ∫ P W_R^2 d^3k/(2 pi)^3`; nu ≈ 2–2.5 gives an early-forming, relatively quiet halo, and extra constraints on the tidal tensor/velocity shear can dial the spin and merger history.
7. Zoom multi-mass load without MUSIC: generate the field once on the fine grid for the whole box (128^3–256^3 is fine on CPU/WASM or GPU), then keep fine particles only inside the Lagrangian region (a sphere ~2 R_L, or better the set of particles that end inside ~3 R_vir in a quick low-resolution PM pre-run — which a real-time code can do in seconds) and replace the rest by 8x and 64x heavier particles averaged over 2^3 and 4^3 blocks (average displacement = mass-weighted mean; this is the simple "degrade outside" approach, adequate for a visual simulator). Budget example: fine mass 1e6 Msun in a (4 Mpc)^3 region ≈ 2.5e6 particles, coarse remainder of a 10 Mpc box at 64x mass ≈ 0.6e6 particles (my arithmetic).
8. 2D variant: to give a 2D field the same variance per ln k as the 3D universe use `P_2D(k) = k P_3D(k)/pi` (from `k^2 P_2D/2pi = k^3 P_3D/2pi^2`); Zel'dovich in 2D is identical with 2D FFTs.

### Gaps
- Did not verify the EH/BBKS coefficients against the papers this session (recalled); validate numerically against CAMB/CLASS output once.
- No browser/JS implementation of MUSIC-style ICs or Hoffman–Ribak constraints was found.
- The Michaux et al. (2021) glass-vs-grid quantitative comparison and specific starting-redshift tests were not read (abstract-level only).
- How reliably a 10–25 Mpc box yields a disc-dominated (quiet merger history) halo is a physics/statistics question not answered here; expect to curate seeds.

---

## 6. Gas dynamics options and GPU suitability

### Takeaway
The lowest-cost route to shock dissipation with good angular-momentum behaviour in a PM-based real-time code is a **grid-hybrid particle method (APIC/MLS-MPM-style transfers with an isothermal or cooled ideal-gas pressure) sharing the gravity deposit grid** — published WebGPU demos already run 1e5–3e5 such particles in 3D; SPH is the fallback when no grid is wanted but its neighbour search is 3x+ slower in the browser, and Eulerian/AMR/moving-mesh/MFM schemes are either too diffusive for poorly resolved rotating discs or too complex.

### Cited Findings
- GIZMO (Hopkins 2015): mesh-free Lagrangian Godunov methods (MFM/MFV) conserve mass, momentum, energy exactly with no artificial diffusion terms, and show "superior angular momentum conservation compared to all other methods we study"; versus SPH: "dramatically reduced 'particle noise' & numerical viscosity", sharp shocks; versus AMR/fixed grids: "dramatically reduced advection errors & numerical overmixing"; can follow hundreds of orbits of gaseous discs where AMR and SPH break down within a few. [V] — [arXiv:1409.7395](https://arxiv.org/abs/1409.7395)
- GADGET-2 SPH (entropy-conserving): `rho_i = sum_j m_j W(r_ij, h_i)`; `(4 pi/3) h_i^3 rho_i = N_sph m`; `dv_i/dt = -sum_j m_j [ f_i P_i/rho_i^2 ∇W_ij(h_i) + f_j P_j/rho_j^2 ∇W_ij(h_j) ]`, `P = A rho^gamma`; artificial viscosity `Pi_ij = -(alpha/2) (c_i + c_j - 3 w_ij) w_ij / rho_ij` for approaching pairs, `w_ij = v_ij·r_ij/|r_ij|`, alpha ≈ 0.5–1.0; Balsara shear limiter multiplies viscosity by `(f_i+f_j)/2`, `f_i = |div v|/(|div v| + |curl v|)` to reduce spurious angular-momentum transport in shear flows. [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- Browser SPH vs MPM: in `webgpu-ocean`, SPH (Müller-style, Hoetzlein fixed-radius neighbour search) topped out at ~30,000 particles on integrated graphics because "neighbor search is really expensive", whereas MLS-MPM (no neighbour search; P2G via fixed-point atomics) reaches ~100,000 particles on integrated graphics and ~300,000 on "decent GPUs", at 2 sim steps per frame with screen-space fluid rendering. [V] — [matsuoka-601/webgpu-ocean](https://github.com/matsuoka-601/webgpu-ocean); a CGWorld report cites ~500,000 particles on an RTX 3060 laptop (less verified). [S] — [CGWorld](https://cgworld.jp/flashnews/202501-matsuoka-601-LiquidSim.html)
- EA SEED's PB-MPM (Lewin, SIGGRAPH 2024) is an open-source (BSD-3) **WebGPU** MPM implementation with a live demo; Firefox not supported, mobile poorly supported at time of writing of its README. [V] — [electronicarts/pbmpm](https://github.com/electronicarts/pbmpm)
- Another WebGPU MPM project runs ~200k particles (fluid/jelly/snow). [S] — [chetan-parthiban/WebGPUMPM](https://github.com/chetan-parthiban/WebGPUMPM)
- Eulerian finite-volume on GPUs: Cholla (CTU + PPM + exact/Roe/HLLC Riemann solvers, CUDA) updates ~5–20 million cells per GPU-second on 2014-era GPUs (e.g. 6.7e6 cells/s 3D with 3rd-order reconstruction on K20X; 1.8e7 cells/s 2D second-order Roe); the 2024 MHD version reaches ≈2.6e8 cell updates/s on an A100 with HLLD + second-order reconstruction. [S] — [Schneider & Robertson 2015, arXiv:1410.4194](https://arxiv.org/abs/1410.4194), [Caddy & Schneider 2024, arXiv:2402.05240](https://arxiv.org/html/2402.05240v2)
- Reference methods: AREPO moving mesh [R] — [Springel 2010, arXiv:0901.4107](https://arxiv.org/abs/0901.4107); APIC (affine particle-in-cell; angular-momentum-conserving particle↔grid transfers without FLIP noise) [R] — [Jiang et al. 2015, doi:10.1145/2766996](https://dl.acm.org/doi/10.1145/2766996); MLS-MPM [R] — [Hu et al. 2018, doi:10.1145/3197517.3201293](https://dl.acm.org/doi/10.1145/3197517.3201293); sticky-particle gas clouds with inelastic collisions in galaxy discs [R] — [Combes & Gerin 1985](https://ui.adsabs.harvard.edu/abs/1985A%26A...150..327C)
- Mocz's ~100-line pedagogical codes exist for SPH, finite volume, lattice Boltzmann, PIC and N-body (Medium series). [V] — [philip-mocz.medium.com](https://philip-mocz.medium.com/), [SPH tutorial](https://philip-mocz.medium.com/create-your-own-smoothed-particle-hydrodynamics-simulation-with-python-76e1cec505f1)

### Inferences
**Ranking for this project (cost → fidelity):**
1. *Barotropic "PM pressure" (cheapest; pressure but no shocks).* For an isothermal or polytropic gas the pressure acceleration is a gradient of the specific enthalpy: `a_P = -∇h`, `h = c_s^2 ln(rho)` (isothermal) or `h = gamma/(gamma-1) K rho^(gamma-1)`. So after depositing gas density on the PM grid, add `h(rho_gas)` to the gravitational potential seen by gas particles before differencing — zero extra passes. This gives Jeans support and an effective equation of state, but particles remain collisionless: streams interpenetrate, there is no shock dissipation, and noise in rho feeds straight into forces (needs TSC + ≥ ~8–16 gas particles per cell).
2. *Add grid-mediated collisions (recommended baseline).* Deposit gas momentum as well as mass; grid velocity `u = (sum w m v)/(sum w m)`. Relax each gas particle toward the local grid velocity (pure PIC replacement is maximally dissipative; a blend/relaxation `v += (u(x) - v)(1 - exp(-dt/tau))` is a BGK-like collision term). Because the transfer conserves linear momentum cell-by-cell, the kinetic energy of *relative* motion is what gets dissipated (it should be added to particle internal energy u_i, then removed by cooling) — this is the shock. The user's current "kinetic gas with a cooling term" is physically this idea; the essential detail is that random velocities must be damped *relative to the local mass-weighted mean flow obtained from a momentum deposit*, never toward zero or toward a smoothed field built from different weights, otherwise angular momentum leaks and discs collapse or never settle.
3. *APIC / MLS-MPM gas (best value).* Same passes as (2), plus each particle carries a 2x2/3x3 affine matrix C; P2G deposits `w m (v + C (x_cell - x_p))` and the pressure force as an MLS-MPM stress impulse (`-dt * V_p * (4/dx^2) * sigma * w * (x_cell - x_p)` for quadratic B-spline weights w, sigma = -P I for an inviscid gas, V_p = m/rho_p, P from the particle's own density/entropy — check against Hu et al. 2018 / nialltl's MPM guide); grid update adds gravity from the FFT solve of the *same* deposited mass; G2P gathers v and C. APIC transfers conserve angular momentum, remove PIC's excess viscosity and FLIP's noise. Add a small bulk artificial viscosity (∝ -div v when converging) for strong shocks. Limitations: resolution is tied to the grid (use the same nested levels as gravity; transfer on the finest level containing the particle), and numerical viscosity scales with cell size, so the disc needs ≳ 4–8 cells per scale length to avoid spurious inflow.
4. *SPH (density–entropy + Balsara-limited viscosity; pressure–entropy if mixing matters).* Grid-free, adaptive, conserves angular momentum pairwise; costs a sorted uniform-grid neighbour search each step and 30–60 neighbours per particle, and adaptive h makes fixed cell lists inefficient in highly clustered gas (use h clamped to [h_min, h_max] with nested cell lists, or cell size = 2h_max per level). In browser demos SPH carried ~3x fewer particles than MPM. Choose it only if a grid-free 3D version with a tree gravity solver is the goal (native).
5. *Eulerian Godunov (HLLC, piecewise-linear) on the nested grids.* Trivially GPU-friendly (stencil passes, works even in WebGL2) and gives proper shocks; at Cholla-like rates a 512^2 grid is essentially free and 128^3 at 60 fps (1.3e8 cell-updates/s) is near the limit of a mid-range card in WebGPU. But fixed Cartesian grids are not Galilean invariant and advect angular momentum poorly unless the disc is very well resolved; gas would then be a field (volume-rendered) rather than particles, and star formation must spawn particles from cells. Good choice for a 2D version where 1024^2–2048^2 grids are affordable; second-best in 3D.
6. *MFM/MFV (GIZMO).* Best Lagrangian accuracy and angular momentum, but needs per-particle gradient matrices plus a Riemann solve per neighbour pair (~2x SPH cost and much more code). Native-only stretch goal.
7. *Moving mesh (AREPO), full AMR.* Not feasible for one developer on WebGPU (parallel Voronoi/tree mesh maintenance).
8. *Lattice Boltzmann.* Standard LBM is weakly compressible and limited to low Mach number; galactic gas is highly supersonic and strongly compressible. Not suitable.
9. *Position-based fluids / incompressible PIC-FLIP.* Enforce incompressibility — the opposite of what collapsing, cooling gas needs. Borrow their *infrastructure* (sorted cell lists, atomics P2G, APIC transfers), not their pressure solves.

**Bottom line on "shock dissipation with angular-momentum conservation at lowest cost":** option 3 (APIC/MLS-MPM gas with isothermal or cooled ideal-gas EOS on the gravity grids). It adds two per-particle passes (P2G, G2P) to a PM code that already has deposit and gather, needs no neighbour search, and has existence proofs in WebGPU at the required particle counts.

### Gaps
- I found no published use of APIC/MLS-MPM for self-gravitating astrophysical gas; the recommendation is an engineering inference, and its numerical viscosity/angular-momentum behaviour in thin rotating discs should be tested (e.g. a Keplerian-disc survival test as in the GIZMO paper) before building on it.
- LBM/PBF suitability statements are from general knowledge, not sourced this session.
- No WebGPU finite-volume compressible hydro benchmark was found; Cholla numbers are native CUDA.

---

## 7. Sub-grid cooling, star formation and feedback per particle on the GPU

### Takeaway
All standard sub-grid recipes are local per-particle updates plus one extra deposit (feedback energy/momentum onto the gas grid), so they are GPU-trivial; the hard part is numerical overcooling, handled by stochastic "heat a few particles a lot" injection, temporary cooling shut-off, or kinetic kicks, plus a pressure floor to stop artificial fragmentation.

### Cited Findings
- The "overcooling problem": supernova energy injected thermally into dense, poorly resolved gas is radiated before it can do work; known since Katz et al. (1996). [S] — [review, arXiv:1612.06891](https://arxiv.org/pdf/1612.06891)
- Dalla Vecchia & Schaye (2012) stochastic thermal feedback: the temperature jump `Delta T` of heated gas is an input parameter (heated particles must reach ≳ 10^7.5 K); for fixed energy fraction f_th the probability that a neighbour is heated is inversely proportional to Delta T. [S] — [arXiv:1203.5667](https://ar5iv.labs.arxiv.org/html/1203.5667); adopted by EAGLE. [S] — [Schaye et al. 2015, arXiv:1407.7040](https://arxiv.org/pdf/1407.7040)
- Alternative: switch off radiative cooling for a time in supernova-heated gas (blast-wave feedback, Stinson et al. 2006). [S] — [Leiden thesis summary](https://scholarlypublications.universiteitleiden.nl/access/item%3A2945665/view)
- GADGET-family production runs combine radiative cooling/UV heating with sub-resolution multiphase star-formation models (details in cited follow-up papers). [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- Stochastic star formation (Stinson et al. 2006 / Katz 1992 lineage): eligible gas (dense, cool, converging) forms a star particle with probability `p = (m_gas/m_star) [1 - exp(-c_* dt/t_form)]`, c_* ≈ 0.05, `t_form` = dynamical time `1/sqrt(4 pi G rho)`. [R] — [Stinson et al. 2006, astro-ph/0602350](https://arxiv.org/abs/astro-ph/0602350)
- Effective equation of state for unresolved multiphase ISM + kinetic winds [R] — [Springel & Hernquist 2003, astro-ph/0206393](https://arxiv.org/abs/astro-ph/0206393); pressure-law star formation and polytropic floor `P ∝ rho^(4/3)` to keep the Jeans mass resolved [R] — [Schaye & Dalla Vecchia 2008, arXiv:0709.0292](https://arxiv.org/abs/0709.0292)

### Inferences
- GPU-friendly minimal model (one pass over gas particles, one over stars):
  - *Cooling:* tabulated `Lambda(T)` in a small 1-D texture; update `u` with the exact/implicit isochoric step `du/dt = -n_H^2 Lambda/rho` sub-cycled or integrated analytically per particle (explicit Euler will overshoot); temperature floor ~1e4 K (or lower with a Jeans pressure floor).
  - *Pressure floor:* enforce `P ≥ K_J rho^(4/3)` chosen so the Jeans length ≥ ~4 finest cells (Truelove-type criterion) — on a PM/MPM code this is what prevents the gas from collapsing into single-cell clumps that then scatter stars and destroy the disc.
  - *Star formation:* Schmidt law `d rho_*/dt = eps_ff rho/t_ff`, `t_ff = sqrt(3 pi/(32 G rho))`, eps_ff ≈ 0.01–0.02; implement stochastically per particle with a hashed PRNG keyed on (particle id, step): convert the whole gas particle to a star particle with `p = 1 - exp(-eps_ff dt/t_ff)` when `rho > rho_thresh` and `div v < 0` and T below a threshold. Converting in place (flip a type flag, stamp birth time) avoids dynamic allocation on the GPU.
  - *Stellar ageing:* store birth time; luminosity/colour from age in the render shader (blue <100 Myr, yellowing after) — this is what makes arms *look* like arms, since young stars trace the gas shocks.
  - *Feedback:* each star particle with age < ~30 Myr deposits energy (≈1e49 erg per Msun formed, i.e. 1e51 erg per ~100 Msun — standard figure, recalled) to the gas. With a grid-hybrid gas scheme, P2G-deposit feedback energy (and optionally radial momentum) to the grid and gather it in the gas G2P pass; make it stochastic à la Dalla Vecchia–Schaye (heat a gas particle to ~10^7.5 K with probability chosen to conserve energy on average) and/or zero the cooling rate of heated particles for ~10–30 Myr. Kinetic "kick" feedback (add a random-direction velocity of 50–300 km/s to a few particles) is even simpler and stirs the disc without requiring resolved hot gas.
- Overcooling is as much a resolution artefact as a physics one: with ≥1e5–1e6 Msun gas particles a single SN's energy is spread over ≫ its real swept-up mass; never inject energy smoothly into all neighbours.
- The combination "cooling + pressure floor + low-efficiency stochastic SF + stochastic/kinetic feedback" is also what keeps the disc's Toomre Q near 1–2 (self-regulation), which is the regime where transient multi-arm spirals persist (see §3).

### Gaps
- Stinson/Katz/Springel–Hernquist formulas are recalled, not re-fetched; the search did not return their exact forms.
- No reference was found for these recipes implemented in WebGPU; parameter values will need tuning for the chosen resolution.

---

## 8. State of WebGPU in late 2026: support, limits, features, performance; alternatives

### Takeaway
WebGPU with compute shaders ships by default in Chromium (Windows, macOS, ChromeOS, most Android 12+, and since 2026 mainstream Linux configurations), Safari 26 (macOS/iOS/iPadOS/visionOS) and Firefox on Windows and Apple-silicon macOS; Firefox on Linux/Android/Intel-Mac was still not shipped as of the last wiki update (2 Oct 2026). It is sufficient for a 1e5–few-1e6-particle PM/MPM simulator; the main constraints are integer-only atomics, no 64-bit types, 128 MiB default buffer bindings, optional float32 blending/filtering, and per-dispatch overhead.

### Cited Findings
**Browser support (gpuweb Implementation Status wiki, last edited 2 October 2026)** [V] — [gpuweb wiki](https://github.com/gpuweb/gpuweb/wiki/Implementation-Status)
- Chromium (Dawn): Windows x86/x64, macOS, ChromeOS since 113; Android 12+ on ARM/Qualcomm/Intel GPUs since 121; Imagination GPUs on Android 16+ since 139; Samsung Xclipse and other Android GPUs TBD; Linux: Intel Gen12+ since 144, NVIDIA (driver ≥ 535.183.01) on Wayland since 147, other Linux configurations behind a flag; Windows ARM64 behind a flag.
- Firefox (wgpu): Windows since 141; macOS Apple Silicon since 145 (macOS 26+) and since 147 on all macOS versions; Intel Macs Nightly only; Linux Nightly only ("expects to ship in 2026"); Android behind a flag, off by default.
- Safari: enabled by default in Safari 26 on macOS, iOS/iPadOS, visionOS.
- web.dev announcement "WebGPU is now supported in major browsers" (published 25 Nov 2025) confirms the same baseline and lists Three.js, Babylon.js, PlayCanvas, Unity, TypeGPU, ONNX Runtime, Transformers.js as supporting it. [V] — [web.dev](https://web.dev/blog/webgpu-supported-major-browsers)

**Limits (spec defaults = guaranteed minimums)** [V] — [MDN GPUSupportedLimits](https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedLimits)
- `maxStorageBufferBindingSize` 128 MiB; `maxBufferSize` 256 MiB; `maxUniformBufferBindingSize` 64 KiB; `maxStorageBuffersPerShaderStage` 8; `maxStorageTexturesPerShaderStage` 4; `maxBindGroups` 4; `maxTextureDimension2D` 8192; `maxTextureDimension3D` 2048; `maxTextureArrayLayers` 256; `maxColorAttachments` 8; `maxComputeInvocationsPerWorkgroup` 256; `maxComputeWorkgroupSizeX/Y/Z` 256/256/64; `maxComputeWorkgroupsPerDimension` 65535; `maxComputeWorkgroupStorageSize` 16384 B. Browsers report tiered values; higher limits must be requested in `requestDevice({requiredLimits})`.
- One WebKit bug report quotes Chrome exposing `maxBufferSize` 4 GiB and `maxComputeInvocationsPerWorkgroup` 1024 on some adapter (unverified, adapter-specific). [S] — [WebKit bug 270079](https://bugs.webkit.org/show_bug.cgi?id=270079)

**Optional features that matter here** [V] — [MDN GPUSupportedFeatures](https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedFeatures)
- `float32-filterable` (linear sampling of r32float/rg32float/rgba32float), `float32-blendable` (blending on those formats), `shader-f16` (f16 in WGSL), `timestamp-query` (GPU pass timing), `subgroups` and `subgroup-size-control` (SIMD-style wave ops in WGSL), `texture-formats-tier1/tier2` (more renderable/storage formats; tier2 adds read-write storage for more formats), `core-features-and-limits` vs compatibility mode (`featureLevel: "compatibility"` for D3D11 / GLES 3.1-class devices, with reduced features). MDN gives no per-feature browser table — check `adapter.features.has(...)` at runtime.
- Chrome 145 added the `subgroup_uniformity` WGSL extension; Chrome 151–152 (post dated 12 Aug 2026) added subgroup size control (`@subgroup_size`). [S] — [Chrome: New in WebGPU 151–152](https://developer.chrome.com/blog/new-in-webgpu-151-152), [New in WebGPU 145](https://developer.chrome.com/blog/new-in-webgpu-145?hl=en)
- Atomics: WGSL atomics are 32-bit integer only (`atomic<u32>`/`atomic<i32>`); float accumulation needs fixed-point encoding. [V] — [webgpu-ocean README](https://github.com/matsuoka-601/webgpu-ocean)

**Performance versus native**
- A 2026 arXiv study of WebGPU dispatch overhead (4 GPU vendors, 3 backends, 3 browsers) finds per-operation dispatch overhead dominates for many-small-dispatch workloads: a WebGPU PyTorch backend reached ~11–12% of CUDA throughput for batch-1 LLM inference on an RTX 5090; backend choice (Vulkan vs Metal) is the dominant factor; fusing kernels improved Vulkan throughput by 53%. [S] — [arXiv:2604.02344](https://arxiv.org/abs/2604.02344)
- One blog measurement: wgpu-native on Metal 326.5 vs Chrome WebGPU 170.3 iterations/s (1.92x browser overhead) for a dispatch-heavy workload (single unreplicated measurement). [S] — [dev.to post](https://dev.to/barisgunaydin/i-fused-1500-gpu-dispatches-into-one-heres-what-happened-39op)
- Claims of "80–95% of native" for heavy kernels come from unsourced blog pages. [S] — [gearverify](https://gearverify.pages.dev/guides/webgpu-vs-cuda-deep-dive.html)

**Published browser particle counts**
- Non-interacting GPU particles: 10 million simulated + rendered at ~63 fps on a GTX 1060 (TU Wien thesis, compute shader). [S] — [Peter 2023, TU Wien](https://www.cg.tuwien.ac.at/research/publications/2023/PETER-2023-PSW/PETER-2023-PSW-.pdf)
- MLS-MPM fluid, 3D: ~100k (integrated) / ~300k (decent discrete) in real time; SPH ~30k on integrated. [V] — [webgpu-ocean](https://github.com/matsuoka-601/webgpu-ocean)
- All-pairs gravity: 65K–262K bodies claimed (unbenchmarked). [S] — [vislupus tool page](https://vislupus.github.io/ai-generated-web-tools/nbody-simulation)
- PM gravity in WebGPU "even for millions of particles" (no benchmark given). [V] — [rreusser notebook](https://rreusser.github.io/notebooks/particle-mesh-gravity)

### Inferences
- WGSL scalar types are bool, i32, u32, f32 (and f16 with the feature); there is no f64/i64, so accumulations that need >24 bits of mantissa (total energy diagnostics, positions in a huge box) must use tricks: store positions relative to the nested-level origin or as (cell index u32 + offset f32); do conservation diagnostics on the CPU from read-backs.
- Texture-format practicalities (from the WebGPU core format table, recalled — verify at `www.w3.org/TR/webgpu`): `rgba16float` is renderable/blendable/filterable in core; `r32float`, `rg32float`, `rgba32float` are renderable but need `float32-blendable` to blend and `float32-filterable` to filter; core read-write storage textures are limited to `r32float/r32uint/r32sint`. Storage *buffers* avoid all of this — prefer buffers for simulation state and grids, textures only for rendering.
- Keep the per-step command list short and static: one compute pass with ~10–40 dispatches (deposit, resolve, FFT stages, kernel multiply, inverse stages, gradient, gather/kick/drift) is fine; thousands of tiny dispatches per frame are not (dispatch-overhead evidence above). Run several substeps per frame inside one command buffer.
- WebGL2 remains a viable fallback for *2D PM + grid hydro* (fragment-shader FFT, additive-blend deposit) but has no compute shaders, no atomics and no storage buffers: sorting, cell lists, trees and MPM-style P2G are impractical, and scatter is limited to point rasterisation. A compatibility-mode WebGPU device (GLES 3.1 class) is the better long-term fallback.
- WebAssembly SIMD + threads (shared-memory workers; needs cross-origin isolation headers) is a reasonable CPU path for IC generation and for ≤ ~1e5–3e5 particle PM at interactive rates, not for ≥1e6 particles with gas. (General knowledge; not sourced this session.)
- Going native is warranted only if you want a tree/TreePM or MFM code, >~5e6 particles or 256^3+ grids: `wgpu` (Rust) lets the same WGSL shaders run natively (Vulkan/Metal/DX12) and in the browser, so "write for WebGPU, ship both" is the low-regret path; CUDA/Taichi give the best raw performance and tooling (cuFFT, sorting) but lose the browser.

### Gaps
- Could not confirm status changes after 2 Oct 2026 (e.g. whether Firefox Linux/Android shipped by December 2026) — the wiki text still says "expects to ship in 2026".
- No per-browser availability table was found for `float32-blendable`, `float32-filterable`, `shader-f16`, `subgroups`, `timestamp-query`, or `texture-formats-tier1/2` in Firefox and Safari; feature-detect at runtime.
- No rigorous WebGPU-vs-native benchmark for few-dispatch, compute-heavy kernels (the relevant case here) was found; the 2x and "80–95%" figures are single blog measurements.
- Actual `maxStorageBufferBindingSize`/`maxBufferSize` granted on integrated and mobile GPUs per browser not confirmed.
- No published WebGPU demo combining self-gravity + gas at ≥1e6 particles with measured fps was found.

---

## 9. Open-source reference codes worth reading or porting

### Takeaway
Read GADGET-2/4 for TreePM, time integration and SPH; FastPM/pmwd/JaxPM for compact GPU-friendly PM cosmology; MUSIC/monofonIC for ICs; Bonsai for GPU tree design; webgpu-ocean and EA's PB-MPM for the WebGPU particle-grid machinery; Reusser's notebook for a WebGPU FFT Poisson solver.

### Cited Findings
**Verified/seen this session**
- GADGET-2 paper (TreePM, comoving leapfrog, SPH formulas above). [V] — [astro-ph/0505010](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010)
- Dehnen & Read 2011 review (softening, solvers, integrators). [V] — [arXiv:1105.1082](https://ar5iv.labs.arxiv.org/html/1105.1082)
- Angulo & Hahn 2022 Living Review (ICs, tree/FMM, discreteness). [V] — [arXiv:2112.05165](https://ar5iv.labs.arxiv.org/html/2112.05165)
- FastPM (approximate PM with modified kick/drift; 5–40 steps). [V] — [arXiv:1603.00476](https://arxiv.org/abs/1603.00476)
- GIZMO methods paper. [V] — [arXiv:1409.7395](https://arxiv.org/abs/1409.7395)
- Bonsai (GPU tree code; public fork). [S] — [arXiv:1204.2280](https://arxiv.org/pdf/1204.2280), [github.com/fizxmike/Bonsai](https://github.com/fizxmike/Bonsai)
- pmwd (JAX, differentiable PM, GPU; adjoint method). [S] — [arXiv:2211.09958](https://arxiv.org/pdf/2211.09958), [github.com/eelregit/pmwd](https://github.com/eelregit/pmwd); FlowPM (TensorFlow FastPM, ~10x speed-up over Python PM). [S] — [arXiv:2010.11847](https://ar5iv.arxiv.org/html/2010.11847)
- Cholla (GPU finite-volume hydro). [S] — [arXiv:1410.4194](https://arxiv.org/abs/1410.4194)
- Pedagogical: Mocz's Medium series of ~100-line codes and `pic-python`; his newer JAX GPU project Jaxion. [V] — [philip-mocz.medium.com](https://philip-mocz.medium.com/), [pmocz.github.io](https://pmocz.github.io), [github.com/pmocz/pic-python](https://github.com/pmocz/pic-python). No Mocz *cosmological PM* tutorial was found; closest small codes: [grkooij PM code](https://github.com/grkooij/Cosmological-Particle-Mesh-Simulation) [S], [PySCo](https://www.arxiv.org/abs/2410.20501) [S], [Klypin & Holtzman PM code write-up](https://arxiv.org/pdf/astro-ph/9712217) [S].
- WebGPU building blocks: [rreusser PM gravity notebook](https://rreusser.github.io/notebooks/particle-mesh-gravity) [V]; [webgpu-ocean](https://github.com/matsuoka-601/webgpu-ocean) [V]; [electronicarts/pbmpm](https://github.com/electronicarts/pbmpm) [V]; [wgsl-fft shaders](https://docs.rs/crate/wgsl-fft/0.4.4/source/src/shaders.rs) [S]; [webgpu-radix-sort](https://npmjs.com/package/webgpu-radix-sort/v/1.0.0) [S]; [GraphWaGu Barnes–Hut](https://github.com/harp-lab/GraphWaGu) [S]; [luma.gl GPUFFT2D](https://luma.gl/next/docs/api-reference/experimental/gpu-primitives/gpu-fft2d) [S].

**Recalled links (not opened this session)** [R]
- GADGET-4: [arXiv:2010.03567](https://arxiv.org/abs/2010.03567), code [wwwmpa.mpa-garching.mpg.de/gadget4](https://wwwmpa.mpa-garching.mpg.de/gadget4/) — TreePM/FMM-PM, hierarchical time integration.
- SWIFT: [arXiv:2305.13380](https://arxiv.org/abs/2305.13380), [swift.strw.leidenuniv.nl](https://swift.strw.leidenuniv.nl/) — task-based FMM+PM, multiple SPH flavours, EAGLE-like sub-grid.
- GIZMO public: [tapir.caltech.edu/~phopkins/Site/GIZMO.html](http://www.tapir.caltech.edu/~phopkins/Site/GIZMO.html).
- AREPO public: [arXiv:1909.04667](https://arxiv.org/abs/1909.04667), [arepo-code.org](https://arepo-code.org).
- RAMSES: [astro-ph/0111367](https://arxiv.org/abs/astro-ph/0111367); ENZO: [enzo-project.org](https://enzo-project.org).
- ChaNGa: [github.com/N-BodyShop/changa](https://github.com/N-BodyShop/changa); PKDGRAV3: [arXiv:1609.08621](https://arxiv.org/abs/1609.08621).
- Bonsai Milky Way run (Gordon Bell finalist): [arXiv:1412.0659](https://arxiv.org/abs/1412.0659); main repo [github.com/treecode/Bonsai](https://github.com/treecode/Bonsai).
- GAMER-2: [arXiv:1712.07070](https://arxiv.org/abs/1712.07070), [github.com/gamer-project/gamer](https://github.com/gamer-project/gamer); Cholla repo [github.com/cholla-hydro/cholla](https://github.com/cholla-hydro/cholla).
- HACC: [arXiv:1410.2805](https://arxiv.org/abs/1410.2805); Abacus: [arXiv:2110.11392](https://arxiv.org/abs/2110.11392); GOTHIC: [arXiv:1610.07279](https://arxiv.org/abs/1610.07279).
- FastPM code [github.com/fastpm/fastpm](https://github.com/fastpm/fastpm); pmesh [github.com/rainwoodman/pmesh](https://github.com/rainwoodman/pmesh); nbodykit [github.com/bccp/nbodykit](https://github.com/bccp/nbodykit); JaxPM [github.com/DifferentiableUniverseInitiative/JaxPM](https://github.com/DifferentiableUniverseInitiative/JaxPM); jax-cosmo [github.com/DifferentiableUniverseInitiative/jax_cosmo](https://github.com/DifferentiableUniverseInitiative/jax_cosmo); CONCEPT [github.com/jmd-dk/concept](https://github.com/jmd-dk/concept).
- ICs: MUSIC [arXiv:1103.6031](https://arxiv.org/abs/1103.6031); monofonIC [arXiv:2008.09588](https://arxiv.org/abs/2008.09588); 2LPTic [Crocce, Pueblas & Scoccimarro 2006, astro-ph/0606505](https://arxiv.org/abs/astro-ph/0606505).
- Mocz repos (names recalled): `pmocz/nbody-python`, `pmocz/sph-python`, `pmocz/finitevolume-python`, `pmocz/latticeboltzmann-python` under [github.com/pmocz](https://github.com/pmocz).
- Native portability layers: [wgpu](https://github.com/gfx-rs/wgpu), [Taichi](https://github.com/taichi-dev/taichi).

### Inferences
- Most directly portable to WGSL (small, array-oriented, PM-only): FastPM/pmwd/JaxPM time stepping and LPT; the grkooij/PySCo Python PM codes; Reusser's notebook; webgpu-ocean's P2G/G2P atomics passes.
- Most valuable to *read but not port*: GADGET-4 (force split, time integration), Bonsai (GPU tree layout), GIZMO (what good gas-disc behaviour requires), MUSIC (multi-scale noise and zoom ICs).

### Gaps
- Repository URLs tagged [R] were not opened this session; a few projects have migrated hosts over the years (e.g. MUSIC and RAMSES from Bitbucket to GitHub), so links should be checked.
- Did not find timings for pmwd/JaxPM at 512^3 on a consumer GPU.

---

## 10. Explicit recommended stacks (2D and 3D; mid-range discrete vs integrated GPU)

### Takeaway
Build a nested-grid PM + grid-hybrid gas code in WebGPU compute shaders with storage buffers and fixed-point atomics; ship a 2D "thin-disc-in-3D-gravity" version first (it reaches the required disc resolution on any GPU), then a 3D version with 3–4 nested 128^3 levels.

### Cited Findings
- Anchors for the budgets below: MLS-MPM in WebGPU at ~100k particles (integrated) / ~300k (discrete) in 3D with 2 substeps/frame [V] — [webgpu-ocean](https://github.com/matsuoka-601/webgpu-ocean); 10M trivial particles at 63 fps on a GTX 1060 [S] — [TU Wien thesis](https://www.cg.tuwien.ac.at/research/publications/2023/PETER-2023-PSW/PETER-2023-PSW-.pdf); spiral arms need ≳3e6 disc particles to persist 10 Gyr in pure stellar 3D discs, 3e5 fades in a few Gyr [V] — [Fujii et al. 2011](https://arxiv.org/abs/1006.1228); TreePM split parameters r_s = 1.25 cells, R_cut = 4.5 r_s [V] — [Springel 2005](https://ar5iv.labs.arxiv.org/html/astro-ph/0505010); default WebGPU buffer-binding limit 128 MiB [V] — [MDN](https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedLimits); FastPM-style 10–40 global steps suffice for the large-scale phase [V] — [arXiv:1603.00476](https://arxiv.org/abs/1603.00476).

### Inferences
(Everything below is a design recommendation with unmeasured performance estimates.)

**(a) 2D version**
- Gravity: nested PM, N = 512^2 (integrated) or 1024^2 (discrete) per level, ~5 levels at 4x refinement (10 Mpc → 2.5 → 0.625 → 0.156 → 0.039 Mpc; finest cells ≈ 76 pc at 512^2) or ~8 levels at 2x, centred on the target halo's centre of mass (recentre every few steps by shifting whole cells); coarsest level periodic; finer levels use the precomputed FFT of the compact band-limited kernel with a guard band (§1). Choose the kernel family once: thin-sheet 3D gravity `-2 pi G exp(-k eps)/k` (recommended; eps ≈ 1.5 finest cells ≈ 0.2–0.3 kpc) or true 2D `-2 pi G_2D/k^2`. TSC deposit via fixed-point atomics; spectral gradient; same kernel for gather.
- Dark matter: 2D cannot have a pressure-supported 3D halo; either let 2D dark matter form its own "hot disc" halo (needs high velocity dispersion from the collapse — it will, via violent relaxation) or add an analytic/frozen halo force (rigid NFW/logarithmic profile that grows with the collapsed mass). The second is far more robust for arm formation because a live 2D halo is a strong source of noise.
- Gas: APIC/MLS-MPM isothermal-plus-cooling gas on the same nested grids (or, alternatively in 2D, an Eulerian HLLC finite-volume gas on the two finest levels, 1024^2 each).
- Time: global KDK; comoving factors until z ~ 2, then fixed physical finest box.
- ICs: 2D Gaussian field with `P_2D = k P_3D/pi`, Zel'dovich from the PM solver, glass or blue-noise load, peak recentring.
- Budget (estimates): integrated GPU — 3e5–1e6 particles, 512^2 x 5 levels (≈5 x ~4 ms of FFT per full solve, coarse levels at reduced rate), 1–2 substeps/frame; mid-range discrete — 2–4e6 particles, 1024^2 x 5 levels (≈5 x ~3 ms), 2–4 substeps/frame. Both give ≥200 cells across a 30 kpc disc; aim to have ≥1e6 of the particles end up in the target disc+halo (zoom load), which is the regime where arms can form and persist (integrated-GPU particle counts are at the low edge of that regime).

**(b) 3D version**
- Gravity: nested PM with 128^3 per level (16 MiB complex f32; guard band rather than full zero-padding, §1), 4–6 levels at 2–4x refinement (10 Mpc → ~40–80 kpc finest box, ~0.3–0.6 kpc cells); 4-point FD gradient; coarse levels updated every 2–4 substeps. Integrated GPUs: 64^3 levels (finest cells ~1 kpc over a 64 kpc box — marginal for arms; expect bars/flocculent structure rather than crisp grand-design arms).
- Optional later: P3M short-range correction on the finest level only (sorted cell list, erfc-split pair force within 4.5 r_s) to push force resolution to ~100 pc in the disc.
- Gas: MLS-MPM/APIC gas on the finest 2–3 levels; pressure floor tied to the finest cell.
- ICs: 128^3 fine field → zoom multi-mass load (§5) ≈ 2.5e6 fine + 0.6e6 coarse particles at 1e6 Msun fine mass for a 1e12 Msun halo; baryons as a second particle species split from the fine particles (Omega_b/Omega_m by mass).
- Budget (estimates): mid-range discrete — 1–3e6 particles total at ~30–60 steps/s with 128^3 levels (FFT of 4–5 levels at an estimated ~7 ms each is the dominant cost, hence the multi-rate coarse levels); integrated — 1–3e5 particles with 64^3 levels (matches the 100k MLS-MPM figure measured for webgpu-ocean).
- If 3D arm quality is the priority and the browser budget is insufficient, the same WGSL runs under native `wgpu` with raised limits (256^3 levels, 5–10e6 particles) — design the code so limits are parameters.

**Implementation order (each step is testable):** (1) WGSL FFT + periodic PM, reproduce Reusser's notebook; (2) comoving factors + Zel'dovich ICs, check linear growth D(a) and the power spectrum; (3) zero-padded isolated solve + two nested levels, test with a Plummer sphere/exponential disc in equilibrium (does an isolated Q≈1.3 disc with 1e6 particles grow arms? — it should, independent of cosmology; this isolates solver problems from cosmological ones); (4) more levels + recentering; (5) APIC gas + cooling + pressure floor, Keplerian/galactic disc survival test; (6) star formation/feedback; (7) zoom ICs with constrained peak.

### Gaps
- All particle-count/fps budgets here are extrapolations from the few published WebGPU data points and memory-bandwidth arithmetic; none is measured for this algorithm mix.
- The behaviour of dark matter in a 2D thin-sheet model (live vs rigid halo) is a modelling choice with no literature guidance found this session.
- Whether a ~10–25 Mpc box with a constrained peak reliably produces a quiescent, disc-dominated galaxy at these resolutions is untested here; expect seed curation and/or constraints on merger history.
