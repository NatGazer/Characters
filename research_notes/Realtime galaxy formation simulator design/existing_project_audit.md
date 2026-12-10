# Audit of the existing "Gravity web: galaxies" WebGL2 simulator: what it implements and why it fails to grow spiral galaxies from a smooth start

Scope and method. The audit is a line-by-line read of `Gravity_web.html` (644 lines, current version), `Gravity_web_original.html` (404 lines), `README.md` and `tools/*.js`. It also uses headless Chromium runs (SwiftShader software GL): those left by an earlier pass (1M particles: default "Smooth universe" to t=30, "Ready-made halo" to t=16), plus two new 262k-particle runs made for this audit, one default and one with all gas physics switched off, and a CPU re-implementation of the default initial conditions. Line references (Lnnn) are to the current file unless marked "orig". Local sources live in a session scratchpad that may later be cleared:
- current page: [Gravity_web.html](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- original page: [Gravity_web_original.html](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web_original.html)
- [README.md](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/README.md)
- measurement logs: [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log), [halo1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/halo1M.log), [A262k_default.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/A262k_default.log), [B262k_nogas.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/B262k_nogas.log)
- profile files: `prof_<step>.json` in the matching `out/<tag>/` folders
- harness: [audit_run.js](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/audit_run.js)
- initial-conditions re-implementation: [ic_am.js](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/ic_am.js)

Units used throughout. One grid cell = 1 length unit. Mean surface density = 1 mass per cell (N² mass in total). Time is `sim.t`, which advances by dt = 0.02 per step. Velocities are in cells per time unit.

## Q1. What is the gravity solver exactly (kernel, mass assignment, FFT, interpolation, softening, periodicity, resolution, dynamic range)?

### Takeaway
The solver is a GPU particle-mesh (PM) code. It convolves the cloud-in-cell (CIC) density with a real-space force kernel, the Plummer-softened 3D Newtonian 1/r² force, using a 512² complex FFT made of fragment-shader passes. The default is therefore razor-thin-disc-in-3D gravity (Fourier-equivalent ≈ 2πG·e^{-kε}/|k|), not true 2D gravity (1/k², logarithmic potential, 1/r force). True 2D is only an optional "1/r" setting. The default supports Toomre/swing-amplification physics. The real limit is dynamic range: a 512-cell periodic box, about 2–3 cells of effective force resolution, and a final galaxy whose baryons sit mostly within 8 cells.

### Cited Findings
- **Force law.** `FS_KERNEL` writes, at each grid offset d (minimum image), the force vector k = −d·(|d|²+ε²)^(−p). It zeroes the Nyquist row and column (`p.x==h||p.y==h`) to keep the kernel odd. `pExp()` returns p = 1.5 for `law:'3'` (default) and p = 1.0 for `law:'2'`. So the default force is −d/(r²+ε²)^{3/2}, a Plummer-softened 1/r² force (3D gravity confined to a plane). The "1/r (true 2D)" option gives −d/(r²+ε²). — [Gravity_web.html L86-90, L308, L74, L582](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Kernel built in real space, not spectrally.** The kernel is the force (not the potential) Green's function, built in real space (Hockney-style). It is packed as a complex field (kx + i·ky), FFT'd once in `buildKernel()`, and stored in `sim.K`. Each step: the real density (written as (ρ−1, 0) by `FS_PREP`) is FFT'd forward, multiplied by K in `FS_MUL` (complex product), and inverse-FFT'd. The real and imaginary parts of the result are then Fx and Fy directly. That is one forward plus one inverse FFT for both force components. — [L103-105, L153-158, L309-310, L453-456](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **FFT.** `FS_FFT` is a radix-2 Stockham-style butterfly, one full-screen pass per stage, log2(M) stages per axis on RG32F textures. `fft()` loops horizontal then vertical. There is no normalisation; the M² factor is divided out in the gravity uniform `uG = G/(M²·a³)`. For M = 512 that is 18 passes per transform, 36 per step. — [L92-99, L295-298, L461](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Mass assignment is CIC done with point sprites.** `VS_DEP` draws each particle as a 2-px point into an (N+2)² target with a one-cell ghost border. `FS_DEP` weights each covered pixel by (1−|Δx|)(1−|Δy|) (a bilinear tent, i.e. CIC) and accumulates with additive blending (`blendFunc(ONE,ONE)`). Outputs per cell: total mass, gas mass, gas momentum (x, y), and (second target) gas m·v². `FS_FOLD` folds the ghost border back, periodically or by mirror. — [L107-128, L446-450](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Force interpolation** is bilinear (CIC) from the 4 cells around p − 0.5, matching the deposit. — [L171-172](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Softening and grid.** Defaults: ε = 1.2 cells (`eps`), grid N = 512 (`N`). Grid choices are 128–1024. The particle choices are 65k, 262k, 1M, 2M and 4M (`np`), with 1M the default (512² per side on touch devices). — [L73-75, L578-579](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Boundaries.**
  - Default `bc:'wrap'`: periodic, M = N. Positions wrap with `mod(p,uN)`, and the kernel is the minimum image truncated to the ±N/2 square. It is not an Ewald/lattice sum.
  - "Mirror walls": M = 2N. The density is mirrored into the 2N domain and multiplied by `S.wall`, so walls attract, and particles reflect off them.
  - The mean density (uBg = 1) is subtracted before the FFT.
  — [L150-158, L190-194, L435](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Effective G for the default start.** `gEff()` = G·COSMIC_G·hs = 1·1.5·(362/512) = 1.0605, as logged: "gEff":1.0605. — [L299, L306, L469](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
- **Measured dynamic range.** At t = 30 in the 1M default run, 38% of baryon mass is within r < 4 cells and 59% within r < 8 cells of the galaxy centre. 160,419 of the 164,672 star particles (97%) are within r < 8. The stellar surface density is about 654 at r ≈ 1 against about 0.2 at r ≈ 15. — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log); [prof_1500.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/prof_1500.json)
- **Theory: why thin-sheet vs true 2D matters.** In thin-disc (3D) gravity, swing amplification and arm count depend on Toomre Q and the shear rate, and amplification falls rapidly as Q rises. — [Michikoshi & Kokubo 2016, arXiv:1603.00586](https://arxiv.org/abs/1603.00586)

### Inferences
- **The concern about true 2D gravity does not apply to the default.** The default kernel is the 3D Newtonian force in a plane, so the standard thin-disc dispersion relation applies, (ω−mΩ)² = κ² − 2πGΣ|k| + σ²k², with its λ_crit = 4π²GΣ/κ². The worry that true 2D gravity removes the Toomre wavelength applies only if a user picks "1/r (true 2D)". The 1/r option also uses different hand-tuned G constants (0.12, 1200/N²), and the cosmic initial-condition growth rate `om = sqrt(2πG·2π/λ)` is the thin-sheet formula, wrong for the 1/r law. The Kuzmin halo initial conditions do switch formulas by law ([L410-411](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)).
- **Plummer softening acts as a disc thickness.** ε = 1.2 mimics a disc scale height of about 1 cell. CIC deposit plus CIC interpolation smooth by about another cell each, so the force is probably close to Newtonian only beyond about 2.5–3 cells (standard PM behaviour; not measured here).
- **One-galaxy-per-box design wastes the grid.** Box 512 / ε 1.2 gives about 430 resolution elements. But the final object packs about 60% of its baryons into a radius of about 7 softening lengths. The bar, bulge and inner disc therefore live in the regime where the force is smoothed and the timestep is marginal (see Q2). Even the successful "Ready-made halo" disc spans only about 80 of 512 cells.
- **Momentum is conserved; angular momentum is not.** The kernel is odd and deposit and interpolation use the same CIC weights, so there is no self-force and pairwise forces are equal and opposite. But a minimum-image periodic kernel is non-central for any pair separated by more than N/2 along an axis. That is about 44% of pairs in a uniform box (1 − (3/4)²). Angular momentum about any point is therefore not conserved while the matter still fills the box (see Q4 for the measured consequence).

### Gaps
- I did not measure the actual PM force-error curve (force against separation for a test pair) or the force anisotropy at 1–4 cells. A standard two-particle test would settle the exact resolution.
- I did not verify the behaviour on GPUs without EXT_float_blend (half-float deposit; see Q8).

## Q2. How is time integrated, how is expansion modelled, and is there timestep control?

### Takeaway
The integrator is a fixed-step (dt = 0.02) kick-then-drift symplectic Euler, which is leapfrog-equivalent, applied in one fragment-shader pass. There is no adaptive or individual timestepping, and velocities are capped at 200 cells per time unit. The "expansion" is a mild, non-self-consistent comoving damping: gravity falls by 1/a³ and a 2H drag is applied, with a ∝ (1+t/T0)^{1/6}. The core of the formed galaxy gets only about 5–15 steps per orbit.

### Cited Findings
- **Update order in `FS_UPD`.** First gas cooling (v += α·u − α·v), then pressure is added to the acceleration, then v += a·dt, then v *= (1 − 2H·dt), then the speed is capped at 200, then p += v·dt, then the position is wrapped or reflected. Forces are evaluated once per step at the old positions. — [Gravity_web.html L170-195](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Fixed step and frame rate.** dt = 0.02 by default (UI slider 0.005–0.1), `sub` = 1 step per frame by default (1–8). There is no Courant or acceleration-based criterion anywhere. — [L75, L587-588, L534](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Expansion parameters.** e = `S.expand` = 0.25, T0 = 10/hs (= 14.1 for the default start), aa = (1+t/T0)^{2e}, H = (2e/3)/(T0+t). Gravity uniform G/(M²·aa); drag 2H. The pressure and star-formation "Jeans" terms also scale by 1/aa. Halo and cloud starts have no expansion. — [L460-463](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Effective G falls with time.** Logged G_eff = 1.061 at t = 0, 0.867 at t = 7, 0.683 at t = 20 and 0.600 at t = 30, with aa = 1.77 at t = 30. — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
- **Measured core speeds.** At t = 30, v_c inferred from enclosed mass is about 64–69 cells/time at r = 1–3. vmax = 166, and 135 particles exceed 150. — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log); [prof_1500.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/prof_1500.json)
- **Original version expansion.** It used e = 1 (EdS-like a ∝ (1+t/10)^{2/3}), plus a uniform 0.03 velocity drag labelled "Cooling", and a speed cap of 120. — [Gravity_web_original.html L74-75, L132-133, L272-273](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web_original.html)

### Inferences
- **Integrator.** Symplectic Euler with velocities read as half-step values is leapfrog (2nd order, symplectic). The initial-condition velocities are not offset by half a step (negligible). Cooling, Hubble drag, supernova kicks and the speed cap make the scheme non-conservative by design.
- **Timestep resolution in the core is poor.** Orbital period at r = 3 cells with v ≈ 69 is 2π·3/69 ≈ 0.27, about 14 steps. At r = 1 it is about 0.09, about 4–5 steps. A core particle moves about 1.4 cells per step, comparable to the softening. About 38% of the baryons (r < 4) are therefore integrated with too few steps per orbit, adding numerical heating and precession in exactly the bar/bulge region.
- **The expansion is cosmetic.** In this 2D sheet the uniform background exerts no force, so there is no Friedmann link between ρ̄, G and H. Perturbations grow exponentially at the thin-sheet Jeans rate ω = √(2πGΣk), not as δ ∝ a. For the box mode, ω ≈ 0.29 per time unit against H(0) ≈ 0.012: gravity is about 25x faster than expansion. Expansion mainly makes G_eff fall about 44% by t = 30. It also makes bound objects shrink in comoving (grid) units, roughly by a = aa^{1/3} ≈ 1.21 by t = 30, which slightly worsens the cells-per-galaxy problem.

### Gaps
- I did not test how sensitive the results are to dt (for example dt = 0.01 or 0.005). The README lists ~50 runs but none varying dt.

## Q3. How is gas modelled (pressure, hydrodynamics, shocks?), and how do cooling, star formation and feedback work? Are they physically sensible?

### Takeaway
The "gas" is collisionless particles with three additions: (1) a BGK-like relaxation of each particle's velocity toward the CIC-averaged local gas velocity (called "cooling"); (2) a density-only γ = 2 pressure floor acting like a Jeans floor; (3) a stochastic Schmidt-law conversion to stars, plus random velocity kicks for star-forming gas. There is no hydrodynamics: no energy equation, no pressure that depends on temperature, no shocks, and no viscosity that stops thin gas streams interpenetrating. So until the gas reaches about 12–20x mean gas density it behaves exactly like dark matter.

### Cited Findings
- **Grid "temperature".** `FS_FOLD` gives each cell its gas bulk velocity u = Σmv/Σm and T = ½(Σmv²/Σm − u²), the 1D velocity-dispersion squared. — [Gravity_web.html L116-128](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Cooling.** In `FS_HYD`, α = 1 − exp(−[cool·hs·min(1, ρ_g/RHO_KNEE)·max(0, 1 − T_fl/T) + shock·max(−∇·u, 0)]·dt), with:
  - T_fl = T_WARM·(1 − smoothstep(2, 6, ρ_g));
  - RHO_KNEE = 5, T_WARM = 80;
  - cool = 0.3, giving a rate of 0.212 per time unit at the knee;
  - shock = 0, and `shock` is not in the UI list `C`.
  `FS_UPD` then applies v ← v + α·u − α·v using CIC-interpolated α·u and α. — [L130-148, L177-178, L452, L467, L576-611](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Pressure.** a += uGp·(−∇ρ_g), using central differences on the gas-density grid, with uGp = jeans·G/aa and jeans = 3.5. The comment describes it as P = K·ρ², a "2-D adiabat" whose Jeans length does not depend on density. Temperature does not enter this force. — [L133-137, L148, L179, L463](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Star formation.** A gas particle is eligible if interpolated ρ_g > RHO_SF = 3 and its own peculiar speed² |v − u|² < 2·max(T_SF = 30, uTJ·ρ_g), with uTJ = 2G/(aa·hs). Conversion probability per step is 1 − exp(−sf·hs·√(ρ_g/3)·dt), with sf = 0.035. The particle flips type in place (`at.x = 2`, birth time stored) and keeps its mass and velocity. There is no stellar mass loss or return. — [L180-185, L463, L467](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Feedback.** Every step, each star-forming-eligible gas particle (not each newly formed star) gets a random-direction velocity kick of size fb·√hs·√(−2 ln U · x · dt), with x = √(ρ/3) and fb = 2. This is a velocity random walk (heating), with no energy budget per supernova, no delay, no outflow and no momentum shell. — [L183, L463](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Species and initial state.** Gas and dark-matter particles are interleaved on a checkerboard. Both start with the same velocity field plus the same thermal noise (V_WARM = 6.5 per component). The README itself names "make the gas behave like a real fluid" (elastic collisions, shock heating) as the untested next step. — [L419-430](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [README.md](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/README.md)
- **Logs confirm gas tracks dark matter until it is dense.** In the 1M default run at t = 7, baryon and dark-matter specific j agree in every radial shell (r < 64: −649 vs −635; r < 128: −1250 vs −1253). Gas and dark matter vrms are also equal (26.75 vs 27.53). — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
- **The gas disc stays hot.** In the 1M default run at t = 30, gas σ_R ≈ 19–24 at r = 11–31 cells with gas v_φ ≈ 33–48, so v/σ ≈ 2. In the halo run at t = 16, σ_R ≈ 12–13 with v_φ ≈ 36–39. — [prof_1500.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/prof_1500.json); [halo1M prof_800.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/halo1M/prof_800.json)
- **Star formation is centrally concentrated.** By t = 30, 164,672 of 524,288 gas particles (31%) are stars, and 97% of them are within 8 cells. — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
- **Literature: overcooling causes angular momentum loss.** Without enough feedback, gas cools early into small clumps that sink into larger haloes and give their angular momentum to the dark matter. The result is the classic "angular momentum catastrophe": discs that are too small and too concentrated. — [Navarro & Steinmetz 2000, arXiv:astro-ph/0001003](https://arxiv.org/abs/astro-ph/0001003); summary in [arXiv:0909.4156](https://ar5iv.arxiv.org/html/0909.4156)

### Inferences
- **Cooling is a perfectly inelastic, momentum-conserving sticky-particle collision, not radiative cooling of a heated fluid.** Where it acts, colliding streams lose their relative kinetic energy at once instead of shock-heating first.
- **Below the knee, gas is collisionless.** The rate scales as ρ_g/5, and the T_WARM floor means thin gas whose T is under 80 does not cool at all. So infalling gas streams pass through each other and through the disc, phase-mixing like dark matter. The gas never forms the hot, pressure-supported halo that, in real galaxy formation, keeps its spin and later cools quiescently onto a disc.
- **What the relaxation cannot do.** It cannot damp coherent non-circular flows larger than about 2 cells (bar-driven ovals, radial streams): inside a cell all particles share that velocity. This helps explain why measured σ_R stays at 20–30 in the default disc while the cooling e-fold time (about 4.7 time units) is only about 2.5 orbits at r = 15.
- **The relaxation probably acts as a grid-scale viscosity.** It relaxes toward a 2-cell bilinear average of u. In a shear flow, and especially within a few cells of the centre where the averaging stencil spans a large range of azimuth, that average is slower than the local flow. The effect would be to transport angular momentum outward and mass inward. Not quantified here.
- **The γ = 2 floor is weak in discs.** It gives c_s² = 3.5·G·ρ_g. In the default disc at r = 15, t = 20, that is c_s ≈ 5 cells/time. It is a small contribution and is not tied to temperature.
- **Feedback is not physically scaled.** Heating of about fb²·hs·x per unit time balances the cooling rate at local σ of a few cells/time, which keeps star-forming gas "cold" by the star-formation criterion. It cannot drive outflows or fountains, and it cannot regulate central overcooling. That is exactly the regime of the angular momentum catastrophe.
- **The gas supply runs down.** Star formation converts whole gas particles with no mass return, so the reservoir is consumed (31% by t = 30 and continuing). The blue, young-star arm tracers will fade in long runs.

### Gaps
- I did not isolate how much angular momentum the relaxation-as-viscosity effect removes. A controlled test would be a rotating, cold, axisymmetric gas disc at several cooling rates, measuring j(r) drift.

## Q4. How are the initial conditions generated, where does angular momentum come from, and why does the collapse lose about 88% of it?

### Takeaway
The default "Smooth universe" is not a cosmological power spectrum. It is two narrow-band random fields: a box-wide stream function, which in practice is a single eddy filling the whole periodic box, and a web field at a quarter of the box size. These give Zel'dovich-style displacements with doubled inflow velocities, a hand-imposed flat-rotation-curve swirl, and warm noise. Spin is imposed by hand, not produced by tidal torques, and it is ample: my re-implementation gives total specific j = 1615 cells²/time, about enough for a disc with scale length about 16 cells. The new runs separate two effects:
- **The angular momentum deficit is gravitational/numerical.** The whole-box total j about the galaxy falls to about 55% by t = 20 whether or not gas physics is on. Matter ending in the inner 30 cells keeps only about 20–30% of its j even when fully collisionless.
- **The compactness comes from the gas dissipation.** With cooling on, 28% of baryons end within 8 cells; with it off, 3%.

### Cited Findings
- **The fields.** `field(n, kp, w, r)` makes a Gaussian random field with amplitude ∝ exp(−½[ln(k/kp)/w]²)/k, a log-normal band of width w = 0.3.
  - Eddy field: ψ = unit(field(512, kp/1.4, 0.3)). With kp = max(1, L/scale) = 1 for the default scale = 512, it is dominated by the |k| = 1 box modes. For "same" handedness ψ is rescaled to [0, 1], φ = −ψ² (mean removed, unit RMS).
  - Web field: field(512, 4·kp, 0.3), wavelength 128 cells.
  — [Gravity_web.html L322-326, L349-360, L305](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Particle placement and velocities.** Particles start on a lattice with 20% jitter.
  - Displacement: x −= ∇φ·dE + ∇web·dW, with dE = 1.5·512·0.016 = 12.3 cells and dW = 2.05 cells.
  - Inflow velocity: −(∇φ·dE·vA + ∇web·dW·vW)·V_BOOST, with vA = 0.9·√(2πG·2π/λ) and V_BOOST = 2.
  - Swirl: velocity along φ contours of magnitude cs·|∇φ|/√(|∇φ|² + 0.25), with cs = V_EDDY·swirl = 10.4·1.4 = 14.56.
  - Thermal noise: V_WARM·N(0,1) = 6.5 per component, for gas and dark matter alike.
  — [L361-366, L419-426, L467-469](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **The code's own description.** The code comments say the eddy is a starting condition: "natural tidal spin is too weak to resolve on a 512 grid; with Spin 0 you get non-rotating blobs." — [README.md](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/README.md); [L621](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **My re-implementation of the initial conditions (seed 12345)** reproduces the logged start value of total specific j (−1615 against −1604…−1615 in the logs). It finds:
  - RMS speeds: rotation 11.8, inflow 6.7, thermal 9.2 (2D).
  - v_φ about the eddy centre: ≈ −13.6 from r ≈ 45 to 145 cells, falling to 0 by r ≈ 360.
  - Only 2.3% of mass counter-rotates, with 0.4% cancellation.
  - Signed j < 500 for only 10.9% of mass; j < 1000 for 25%.
  - The innermost 60% of mass by initial radius (r < 216) has mean j ≈ 1675.
  — [ic_am.js](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/ic_am.js) (output reproduced in this audit)
- **Default 1M run: angular momentum of particles that end in the centre** (j multiplied by a², which is conserved for central forces in comoving coordinates):
  - Baryons ending within r < 8 at t = 30 had initial j = −1377 and now have −183 (13% retained). Dark matter in the same region: −981 to −107 (11%).
  - Total specific j over all baryons: −1610 to −803 (50%). All dark matter: −1611 to −891 (55%).
  — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
- **New 262k-particle pair (seed 12345, 1000 steps to t = 20).**

  | Quantity | A: default physics | B: cool = sf = fb = jeans = 0 (all collisionless) |
  |---|---|---|
  | Total baryon j retained | −875/−1612 = 54% | −912/−1612 = 57% |
  | Total dark-matter j retained | 58% | 56% |
  | Total j retained at t = 7 | 73% | 72% |
  | Total j retained at t = 14 | 62% | 59% |
  | Baryon mass within r < 8 | 28% | 3% |
  | Baryon mass within r < 32 | 60% | 20% |
  | j retained by baryons within r < 32 | 29% | 22% |

  The B object is dispersion-dominated: v_φ ≈ 5–12 against σ_R ≈ 30 and v_c ≈ 24–33. — [A262k_default.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/A262k_default.log); [B262k_nogas.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/B262k_nogas.log); [B prof_1000.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/B262k_nogas/prof_1000.json)
- **Particle number is not the limit.** The 262k default run reproduces the 1M run almost exactly at t = 20: r < 8 holds 28% vs 29% of baryons, with 12% vs 11% j retention. — [A262k_default.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/A262k_default.log); [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
- **Ready-made halo, for comparison** (no expansion, equilibrium Kuzmin start): r < 128 baryons keep 92% (t = 8) and 83% (t = 16) of their initial j. The total over the box falls to 64% by t = 16, mostly from dark matter beyond r = 128, near the box edge. — [halo1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/halo1M.log)
- **Original version initial conditions.** A broad power-law field, amplitude k^{−2.2}·e^{−k²/kc²}·(1−e^{−k²/16}) with kc = 2N/24, i.e. structure down to about 24-cell scales. Swirl came from a second such field (β = 2.3). Displacement amp·0.8 = 2.4 cells, inflow factor 0.3, lattice jitter 0.04. — [Gravity_web_original.html L220-247, L75](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web_original.html)

### Inferences
- **The spin budget is adequate; the spin is lost.** If baryons kept j ≈ 1615 and settled into an exponential disc with v_c ≈ 40–50, the scale length would be R_d = j/(2v_c) ≈ 16–20 cells. That is larger than the "Ready-made halo" disc that does grow arms.
- **The total-j loss has nothing to do with gas.** About 45% of the box's total j is lost by t = 20, identically with and without gas physics, and fastest early (about 28% by t = 7, while the matter still fills the box). Internal torques conserve total j. Two explanations are consistent with the code:
  1. Torques from the periodic images and minimum-image kernel, which is non-central for wrapped pairs (about 44% of pairs at the start). The Lagrangian region of the one galaxy is the entire periodic box, so its spin is shared with its own images.
  2. Partly, a minimum-image measurement artefact: particles crossing the half-box line flip their lever arm.

  Either way, angular momentum is not a conserved quantity in this setup. The halo start, whose angular momentum sits well inside the box, keeps most of it in the inner 128 cells. This strongly suggests geometry, not physics. Not yet proven with an isolated-boundary run.
- **Redistribution is the second sink.** The collisionless collapse of one box-wide region through filaments into a single knot is violent relaxation. It produces a hot, slowly rotating object (run B: v/σ ≈ 0.3), and the particles that reach the centre are ones whose j was given away.
- **Dissipation then lets that low-j gas sink.** The inelastic "cooling" removes radial and random energy, so low-j gas sinks deep: 28% within 8 cells in A against 3% in B. Once there, an under-resolved bar (8 cells ≈ 7ε, about 5–15 steps per orbit) torques the rest. This is the 2D analogue of the overcooling/angular-momentum catastrophe.
- **What the README's proposed fix would and would not do.** "Make the gas a real fluid" would address the redistribution and the overcooling (gas would shock and stay at large radius instead of free-streaming with the dark matter). It would not, by itself, address the box-scale total-j leak, which is equally present in the dark matter.
- **The initial conditions are hand-made, not cosmological.**
  - They are two narrow bands, not a CDM-like spectrum, so there is no hierarchy: no early small haloes, no mergers, no substructure.
  - The warm start (σ = 6.5 per component for dark matter too) gives a thin-sheet Jeans length λ_J ≈ σ²/(GΣ) ≈ 40 cells, which suppresses anything finer. It was added deliberately to stop grid-scale clumping (comment at [L419-420](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)).
  - V_BOOST = 2 makes the inflow twice the growing-mode value, a further transient.
  - The thin-sheet growth rate √(2πGΣk) favours small scales, unlike the scale-free δ ∝ a of 3D EdS, which is why the code has to suppress small scales by warmth.

### Gaps
- I ran no isolated-boundary (zero-padded, non-periodic) collapse of a compact rotating region. It would show how much of the total-j loss is periodic-image torque and how much is minimum-image measurement. Patching `FS_PREP` (uW = 0, uBg = 0, M = 2N) in a copy plus a compact cloud initial condition would do it.
- I did not separate the bar-torque contribution in the core from the infall phase (would need j(t) histories of tagged particles).

## Q5. Dark matter vs baryon split, particle masses, noise per cell, and is the disc resolved and cold enough for swing amplification?

### Takeaway
Half the particles are gas and half dark matter, with baryon mass fraction f_gas = 0.25. That gives particle masses 0.125 (gas and stars) and 0.375 (dark matter), a 3:1 ratio. All dark matter lies in the same plane as the disc, as a hot co-planar sheet with about 3x the baryon surface density at disc radii. The default disc has enough particles but is dynamically hot (Q_gas ≈ 4–6 at t = 20, about 9–11 at t = 30) and mostly packed inside 8 cells. The arm-forming halo disc has Q_gas ≈ 1.7–2.5. Particle count is not the bottleneck; disc temperature, concentration and grid scale are.

### Cited Findings
- **Masses.** m0 = N²/Np = 0.25. Gas particles carry 2·f_gas·m0 = 0.125, dark matter 2·(1−f_gas)·m0 = 0.375. Stars inherit gas mass. f_gas default 0.25. — [Gravity_web.html L365, L428-430, L74](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Toomre Q computed from the logged profiles.** Method: κ² = (2v/r²)·d(r·v)/dr from enclosed-mass v_c, Q_gas = σ_R·κ/(π·G_eff·Σ_gas), λ_crit = 4π²·G_eff·Σ_b/κ². Results:

  | Run, time, radius | Q_gas | λ_crit (cells) | Other |
  |---|---|---|---|
  | Default 1M, t = 20, r = 7–19 | 4.2–5.8 | 10–17.5 | arm count m(X = 1.5) ≈ 3–4.5 |
  | Default 1M, t = 30, r = 11–31 | 8.8–11.4 | — | — |
  | Halo 1M, t = 8, r = 3–15 | 1.7–2.5 | 14–20 | — |

  — computed from [cosmic1M prof_1000.json and prof_1500.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/) and [halo1M prof_400.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/halo1M/)
- **The README's own measurement** gives Q ≈ 5 for the default leftover disc against about 2.4 for the halo. — [README.md](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/README.md)
- **Surface densities and dispersions.** Default, t = 30, r = 15: Σ_gas = 5.7, Σ_star = 0.19, Σ_DM = 18.3. Dark matter σ_R ≈ 42 and mean dark-matter v_φ ≈ −20 against v_c ≈ 54. — [prof_1500.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/prof_1500.json)
- **Particles per cell.** Initially about 4 per cell (2 gas, 2 dark matter) on a quiet lattice. In the default disc annulus 8 < r < 32 at t = 20 there are about 164k baryon particles over about 3,000 cells, roughly 50 per cell. — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
- **Literature: swing amplification.** The amplification factor decreases rapidly with Q; pitch angle and radial wavelength grow with Q; the number of arms increases with shear rate at fixed disc-to-halo mass ratio. — [Michikoshi & Kokubo 2016, arXiv:1603.00586](https://arxiv.org/abs/1603.00586). Recurrent spiral activity in simulated discs comes from superposed transient modes. — [Sellwood & Carlberg 2014, arXiv:1403.1135](https://arxiv.org/abs/1403.1135)
- **Literature: heavy dark-matter particles heat discs.** Heating of stellar discs is set mainly by the dark-matter particle mass; the authors recommend m_DM/m_baryon ≈ 1. — [Ludlow et al. 2021, arXiv:2105.03561](https://arxiv.org/abs/2105.03561)

### Inferences
- **Q is the main obstacle.** At Q ≈ 4–10, swing amplification is negligible. The halo disc at Q ≈ 2 sits in the responsive regime, so it grows arms. The measured σ_R includes non-circular (bar) streaming, so the "thermal" Q is somewhat lower, but the same metric separates the two cases cleanly.
- **Resolution is marginal, not fatal, for arms.** λ_crit ≈ 10–20 cells is about 4–8 effective force resolution elements. That is enough for coarse 2–4-armed spirals, but with only about 10 resolution elements across the disc radius, arms will be thick and blobby. Fine arm structure (feathers, spurs, dust lanes) would need about 5–10x more linear resolution on the disc.
- **Co-planar dark matter is unphysical for a disc galaxy.** In 3D, a spheroidal halo adds rotation support without much in-plane surface density at arm scales. Here every dark-matter particle is in the plane. It is hot (Q_DM ≈ 5) and so mostly an unresponsive background, but it is also a rotating hot disc that can join or seed m = 2 (bar) instabilities and exchange angular momentum resonantly with the bar. Its 3:1 particle mass also adds collisional heating (the Ludlow effect), though PM softening limits that.
- **Particle count is not the bottleneck.** The 262k and 1M runs agree; resolution is set by the grid.

### Gaps
- I did not run a Q measurement that excludes streaming motions (for example a dispersion about the local CIC mean velocity).
- I did not quantify how much the hot co-planar dark-matter disc promotes bar formation (would need a run with a rigid analytic halo potential instead of live in-plane dark matter).

## Q6. How is it rendered, and why does it look unimpressive next to astrophotography or TNG-style mock images?

### Takeaway
Rendering is physically motivated but resolution-starved and stylised. Stars and dark matter are additive Gaussian point sprites sized to grid cells. Gas is drawn from the 512² density grid with SPH-like adaptive mip smoothing. A violet-blue gas glow, a violet dark-matter haze, dust reddening, HII pink, mip bloom and a hue-preserving exponential tone map are composited on top. The results:
- **Cosmic-web stage:** a few blurry purple smudges on black.
- **Formed galaxy:** a white, saturated oval bar inside a sparse "glitter" ring of blue sprites in a purple fog, with no arms.
- **Halo start:** a recognisable but soft, purple barred spiral.

### Cited Findings
- **Sprites.** `VS_DISP` draws only stars (r channel = old, g = young, where young = exp(−age/τ) with τ = TAU_YOUNG/hs = 1.7 time units) and dark matter (alpha channel, size 1.8 cells). Star size is 0.6–1.1 cells. Point size is sz·(px per cell), clamped to 1–48 px. Intensity is mass·k²/(0.245·px²). Each star gets a random brightness weight 0.6 + 1.8·h⁸. `FS_DISP` uses a Gaussian falloff exp(−12.5·d²). Blending is additive into a canvas-size RGBA16F buffer with 0.5 "trails" persistence, then mipmapped. — [Gravity_web.html L197-210, L473-486, L467](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Gas from the grid.** `FS_GASC` builds an N² RGBA16F texture: gas density, its "hot" part (log2(1 + T/120)/3), total density; mipmapped. `FS_COMP` picks the mip level as lod = ½·log2(18·m_gas/ρ), up to 5 (about 32 cells), so smoothing widens where there are few particles. It uses a bicubic B-spline at fine level. — [L212-237, L487](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Colours and compositing.**
  - Cold gas ramp from black through violet to (.36, .46, .92). Hot gas ramp to rose.
  - Dark-matter haze (.20, .13, .42)·log2(1 + 2a)/7·dm, with dm = 0.25.
  - Old stars (1, .72, .44); young stars (.52, .72, 1)·22.
  - Dust: starlight × mix(1, exp(−0.1·dust·Σ_cold·(.7, 1, 1.5)), 0.85).
  - HII: (1, .28, .40)·young·min(Σ_cold, 6)·0.1.
  - Bloom: 5 mip taps of starlight at lod 1.5 + 1.4·l.
  - Tone map: L = max channel, m = 1 − e^{−L}, col = mix(col·m/L, vec3(m), 0.7·m⁴), plus ±½/255 dither.
  — [L219-257](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Follow camera.** It eases to zoom (N/(0.36·ripple))^e = 2.78x on the densest gas peak, found from a 64² readback every 20 steps. — [L493-523](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Screenshots** (my own visual judgement):
  - [2_filaments.png](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/shots/2_filaments.png) and [3_knot_forming.png](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/shots/3_knot_forming.png): about a dozen soft purple blobs on near-black, no sharp filaments or haloes.
  - [4_galaxy_from_smooth_start.png](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/shots/4_galaxy_from_smooth_start.png): saturated white oval bar plus a speckled blue ring in violet haze.
  - [cosmic1M s01000_full.png](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/s01000_full.png): full box almost entirely black, one small galaxy in a corner.
  - [cosmic1M s01500_z10.png](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/s01500_z10.png): at 10x, a blown-out white blob with isolated sprite "glitter" on a magenta wash.
  - [galaxy_t30.png](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/galaxy_t30.png) and [5_ready_made_halo_arms.png](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/shots/5_ready_made_halo_arms.png): a two-armed barred spiral, but soft, purple and low in contrast.
- **Original renderer.** 1-px additive points coloured by mean speed (cold violet to hot orange), plus a density-grid glow and tone map 1 − exp(−1.25·col). — [Gravity_web_original.html L139-166](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web_original.html)

### Inferences
Ranked visual problems:
1. **The content itself:** no arms in the default; the bulge holds 97% of the stars inside 8 cells, a stellar surface-density range of about 3000:1 over 15 cells. The tone map's push to white then burns the centre out.
2. **Grid-limited detail:** gas, dust and the dark matter come from a 512² grid. At the 2.78x follow zoom, one cell is about 5 px, and the adaptive LOD blurs thin gas over up to 32 cells. Nothing sharp exists below about 10 px.
3. **Everything is tinted violet:** the cold-gas emission ramp (unphysical in optical light, where neutral gas appears as dark dust and only HII glows pink-red) plus the violet dark-matter haze, so the frame has little colour contrast. Astrophotos and TNG mocks show a yellow-white bulge, blue-white arms, brown dust lanes and a near-black sky.
4. **Star sprites read as glitter, not starlight:** each represents 1/8 of a cell's mean mass, is sized to the grid, and has random brightness.
5. **Young-star colour lasts too long:** τ ≈ 1.7 time units is about one orbital period at r = 15 (2π·15/47 ≈ 2). Real OB-star lifetimes are a small fraction of an orbit, so young-star light here smears around the orbit into rings instead of tracing arm segments.
6. **The web looks poor:** two narrow-band initial-condition scales plus warm dark matter mean there is no hierarchy of small haloes, and the full box is mostly empty black around one galaxy.
7. **Always face-on 2D:** no inclination, no edge-on dust lanes, no depth cues.

### Gaps
- No quantitative image comparison (for example power spectra or colour statistics against TNG mock images) was done; the visual judgement is qualitative.

## Q7. What differs between the original and current versions, and what did the ~50 failed experiments already rule out?

### Takeaway
The original was a pure collisionless 2D cosmic-web toy: mirror walls, broad-band initial conditions, uniform drag as "cooling", and speed-coloured points. The current version adds gas, stars and dark-matter species, the BGK cooling, a pressure floor, Schmidt star formation, supernova kicks, periodic boundaries, single-eddy and halo starts, a follow camera and a much richer compositor. It keeps the same PM/FFT core. Per the README, roughly 50 runs varying eddy shape, spin, expansion, cooling law, supernova strength, warm dark matter, hot-gas start and mirror walls all ended as a bar or a bar with a ring. Never tried, as far as the files show: real hydrodynamics, isolated (non-periodic) gravity, a galaxy region much smaller than the box, a finer timestep or a finer grid for the cosmic start, a non-co-planar or analytic halo, or equal particle masses.

### Cited Findings
- **Original defaults.** `np` 1024 (512 on touch), `N` 512 (256 on touch), mode 'cosmic', law '3', ε = 1.5, dt = 0.02, drag 0.03, amp 3, swirl 0.8, scale 24, expand 1. It had only mirror walls (M = 2N), a single species of mass N²/Np, a speed cap of 120, and starts limited to cosmic, poisson and cold. — [Gravity_web_original.html L72-78, L105-137, L251, L353](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web_original.html)
- **Identical core.** `FS_KERNEL`, `FS_FFT`, `FS_MUL`, the CIC deposit and the bilinear force interpolation are line-for-line the same in both versions (current L86-113 and L171-172 vs orig L84-137). — [current](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [original](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web_original.html)
- **Current defaults.** `bc` 'wrap', fgas 0.25, ε = 1.2, expand 0.25, cool 0.3, jeans 3.5, sf 0.035, fb 2, amp 1, swirl 1.4, scale 512, plus the constants RHO_SF, T_SF, RHO_KNEE, T_WARM, V_WARM, TAU_YOUNG, COSMIC_G, V_EDDY, V_BOOST, WEB_K and EDDY_AMP. — [Gravity_web.html L73-80, L467-469](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **What the README says was ruled out or is known.**
  - The result "held without the fine ripples, without expansion and with slow cooling"; about 50 runs (eddy shape, spin, expansion, cooling law, supernova strength, warm dark matter, hot-gas start, mirror walls) all ended as a bar or a bar plus ring.
  - "Ready-made halo" is the only start that grows arms.
  - Fluid gas is "untested".
  - Testing was headless SwiftShader only; frame rate on real GPUs is unverified.
  — [README.md](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/README.md)
- **The diagnostic tools** measure an angular momentum budget per radius (`jdiag.js`) and radial profiles (`run.js`, `prof.py`). Both hook the page by replacing `build();\nrequestAnimationFrame(loop);`. — [tools/jdiag.js](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/tools/jdiag.js)

### Inferences
- **The experiments only tuned parameters inside the same structure.** All of them kept: one Lagrangian region the size of the box, periodic or mirror minimum-image gravity, collisionless low-density gas, live co-planar dark matter, a fixed 0.02 step, and a 512 grid. My new A/B pair shows that turning gas physics fully off leaves the total angular momentum loss unchanged, so tuning cooling or feedback could never fix it. The structural levers are untested: the geometry and boundary conditions, a real fluid, and resolution and timestep in the core.
- **The scale change in the current version removed the hierarchy.** The original's scale = 24 broad-band initial conditions gave many small objects and a web (a better-looking web, presumably). The current version's single eddy trades that for one large object.

### Gaps
- No screenshots of the original version exist in the project, so its visual baseline could not be judged.
- The README's ~50 runs are not logged in the files, so their exact settings could not be checked.

## Q8. What is the performance architecture, what are its hard ceilings, and what is reusable in a rewrite?

### Takeaway
The architecture is classic WebGL2 fragment-shader GPGPU. Particle state lives in ping-pong RGBA32F textures with two render targets (MRT). Scatter is done by drawing GL_POINTS with additive float blending. The FFT is 2·log2(M) full-screen passes per transform. CPU work per frame is just uniforms, plus a 64² readback every 20 frames for the camera. It is efficient for a uniform-grid PM code, but the ceilings are structural: a uniform mesh (dynamic range about N/ε), no compute shaders, atomics or storage buffers (so no tree, sort-based SPH or adaptive timestep without costly workarounds), and float blending that needs an extension, with a half-float fallback that can overflow.

### Cited Findings
- **State and formats.**
  - Particle state: two framebuffers, each with two RGBA32F attachments, (x, y, vx, vy) and (type, birth time, mass, 0), PW × PW texels.
  - Deposit target: RGBA32F if `EXT_float_blend` is present, else RGBA16F.
  - Display accumulation and gas display: RGBA16F with mipmaps.
  - FFT buffers: RG32F.
  - Required extension: `EXT_color_buffer_float`.
  — [Gravity_web.html L66-70, L273-286, L437-438](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Per step:** 1 point draw (Np points, 2×2 px each, blended) + fold + hydro + prep + 18 forward FFT passes + multiply + 18 inverse FFT passes + update = about 41 full-screen passes at 512² (walls mode: 40 FFT passes at 1024²).
- **Per frame:** fade pass + 1 sprite draw of Np points + mipmap of the canvas-size buffer + gas pass + gas mipmap + composite. One step per frame by default. — [L444-466, L473-491, L532-536](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Readback.** `findPeak()` calls `gl.readPixels` on a 64² mip of the gas texture as FLOAT every 20 steps (a sync stall) to drive the follow camera. — [L497-518](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
- **Measured software speed** (SwiftShader, CPU-only, not representative of GPUs): about 500 ms/step at 1M particles and about 205–220 ms/step at 262k. Real-GPU frame rate is unverified per the README. — [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log); [A262k_default.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/A262k_default.log); [README.md](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/README.md)
- **Simulated time per second.** dt·sub·fps = 0.02·1·60 = 1.2 time units per second at 60 fps, so the default galaxy (t ≈ 14–20) appears after about 12–17 s of wall-clock time at 60 fps. — [L75, L534](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)

### Inferences
- **Possible half-float overflow on mobile.** In the RGBA16F fallback, the kinetic-energy channel Σ m·v² in the core is roughly 0.125·(50–70)² ≈ 300–600 per particle times about 2000 gas particles per core cell, around 10⁶. That exceeds the half-float maximum of 65504, giving Inf temperatures and broken cooling and display on devices without float blending (common on mobile). Not tested.
- **Hard ceilings.**
  - The uniform PM grid caps dynamic range at about 430 (512², ε = 1.2), or about 850 at 1024². A galaxy that is 1–5% of the box can never be well resolved.
  - WebGL2 has no compute shaders, shared memory or atomics, so tree codes, neighbour lists (for SPH) and particle sorting must be emulated with multi-pass fragment tricks (bitonic sort).
  - Scatter is limited by raster operations (blending throughput).
  - One global timestep.
  - WebGPU (compute, storage buffers, atomics) would remove most of these.
- **Reusable in a rewrite:**
  - the force-kernel trick (real-space softened kernel stored as kx + i·ky, so one forward and one inverse FFT give both force components; exact force law, no −1/k² discretisation error);
  - the Stockham FFT pass;
  - CIC point deposit with ghost-border fold;
  - the comoving kick-drift with a² bookkeeping;
  - the SPH-like adaptive mip smoothing for gas display;
  - the hue-preserving tone map and mip bloom;
  - follow-camera peak tracking;
  - the headless Playwright harness and angular-momentum and profile diagnostics (`tools/run.js`, `tools/jdiag.js`, and this audit's `audit_run.js` and `ic_am.js`).

### Gaps
- No real-GPU profiling was possible here (software renderer only), so the actual fps at 1M particles and the cost split between passes are unknown.

## Q9. Ranked list of concrete deficiencies that explain the poor result (physical, numerical, visual)

### Takeaway
In order of impact on "no arms from a smooth start":
1. One galaxy whose Lagrangian region is the entire periodic box, so angular momentum is not conserved (about 45% of the total lost, independent of gas).
2. Collisionless gas below 12–20x mean density plus instant inelastic cooling above it, which lets low-j gas overcool to the centre.
3. Too little resolution and too large a timestep where most of the mass ends up.
4. A dynamically hot, low-surface-density leftover disc (Q ≈ 4–10) inside a co-planar hot dark-matter sheet.
5. Visual choices (grid-limited gas, violet palette, glitter sprites, burnt-out bulge) that make even good dynamics look soft.

### Cited Findings
1. **Angular momentum non-conservation from box-filling single-eddy initial conditions in a periodic minimum-image box (numerical/geometric).** ψ is dominated by the |k| = 1 box modes, and the code itself calls it "one slow eddy as wide as the box". Total specific j about the galaxy falls to 54–57% by t = 20 with or without gas physics (A vs B). The halo start keeps 83–92% inside r < 128. — [L349-355, L620](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [A262k_default.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/A262k_default.log); [B262k_nogas.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/B262k_nogas.log); [halo1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/halo1M.log)
2. **Violent collisionless collapse destroys rotation support.** All-collisionless run B ends as a v/σ ≈ 0.3 blob, and its inner 32 cells keep only 22% of their initial j. In the default, gas and dark matter j are identical through t = 7. — [B262k_nogas.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/B262k_nogas.log); [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
3. **No hydrodynamics; "cooling" is a momentum-conserving sticky relaxation.** It applies only above ρ_g ≈ RHO_KNEE = 5 (20x mean gas density), with a T_WARM = 80 floor in thin gas and shock = 0. Low-j gas sinks: 28% of baryons within 8 cells (A) against 3% (B), rising to 59% by t = 30 (1M). — [L138-148, L177-178](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [A262k_default.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/A262k_default.log); [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log). This matches the classic overcooling/angular-momentum catastrophe. — [arXiv:astro-ph/0001003](https://arxiv.org/abs/astro-ph/0001003); [arXiv:0909.4156](https://ar5iv.arxiv.org/html/0909.4156)
4. **Feedback cannot regulate overcooling.** Feedback is random velocity kicks to star-forming-eligible gas, with no energy budget, delay or outflow. There is no mass return, so 31% of gas is consumed by t = 30, 97% of the stars inside 8 cells. — [L183-184](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
5. **Resolution and timestep are worst where the mass ends up.** ε = 1.2 cells plus CIC smoothing. 59% of baryons within 8 cells (about 7ε). Fixed dt = 0.02 gives about 14 steps per orbit at r = 3 and about 5 at r = 1. Velocity cap 200. — [L75, L188](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [prof_1500.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/prof_1500.json)
6. **The leftover disc is too hot to swing-amplify.** Q_gas ≈ 4–6 (t = 20) and about 9–11 (t = 30), against about 2 in the arm-forming halo start. Amplification falls rapidly with Q. — computed from [profiles](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/); [arXiv:1603.00586](https://arxiv.org/abs/1603.00586)
7. **Co-planar, hot, rotating live dark matter at 3x the baryon surface density, with a 3:1 particle-mass ratio.** It favours bars and adds heating. — [L428-430](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [prof_1500.json](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/prof_1500.json); [arXiv:2105.03561](https://arxiv.org/abs/2105.03561)
8. **Hand-made, non-hierarchical initial conditions.** Two log-normal bands (box and box/4), V_BOOST = 2 (inflow at twice the growing mode), warm dark matter at σ = 6.5 per component (thin-sheet λ_J ≈ 40 cells), and spin imposed by hand. — [L322-326, L360-366, L419-426, L469](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
9. **Cosmetic expansion without a Friedmann link.** G_eff falls from 1.06 to 0.60 by t = 30, and bound objects shrink in grid units. — [L460-463](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [cosmic1M.log](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M.log)
10. **Visual: grid-resolution gas and dust.** 512² with adaptive LOD up to mip 5 gives blurry filaments and no sharp dust lanes. — [L212-237](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [shots/2_filaments.png](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/shots/2_filaments.png)
11. **Visual: violet emission ramps and dark-matter haze.** They tint the whole frame, and neutral gas is drawn as glowing rather than as dark dust. — [L223-224, L242](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
12. **Visual: burnt-out bulge.** Stellar surface density spans about 3000:1, the tone map desaturates to white, and bloom adds more. — [L250-255](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [s01500_z10.png](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/s01500_z10.png)
13. **Visual: glitter sprites and long-lived young-star colour.** Grid-sized star sprites with random brightness up to 4x, and TAU_YOUNG/hs ≈ 1.7 time units (about one orbit at r = 15), which favours rings over arm segments. — [L206-208, L467, L484](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)
14. **Composition.** One small galaxy in an otherwise empty, black 512² box. Face-on only. Follow zoom capped at 2.78x. — [L516-523](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html); [s01000_full.png](/tmp/claude-0/s/223434413873/scratchpad/audit_scripts/out/cosmic1M/s01000_full.png)
15. **Robustness: half-float deposit fallback.** It has overflow risk in the m·v² channel on GPUs without `EXT_float_blend`. — [L69, L110-113, L275](/tmp/claude-0/s/223434413873/scratchpad/gravity_src/gravity/Gravity_web.html)

### Inferences
- **The order matters for a rewrite.** Items 1–3 together explain the README's "60% of baryons within 8 cells keeping about 12% of spin". Item 1 is untouched by any gas-model change; items 2–3 are what the proposed fluid gas would address. Changing only one of these is unlikely to give arms.
- **Suggested design implications** (inference, for the synthesis):
  - Make the galaxy's Lagrangian region a small fraction of the gravity domain: isolated or zero-padded boundary conditions, or a zoom/nested mesh around the forming galaxy.
  - Give the gas real pressure and shocks, even a simple grid-based Eulerian or SPH scheme, so it virialises at large radius and cools onto a disc.
  - Resolve the disc with about 100+ force-resolution elements across and add adaptive or block timesteps in the core.
  - Use a non-co-planar or analytic halo, or at least equal particle masses.
  - Use a hierarchical (broad-band) initial-condition spectrum.
  - For rendering: optical colours (yellow-white bulge, blue young stars, dark dust, pink HII), sub-grid star splats, and a logarithmic/filmic exposure that keeps the bulge from saturating.
- **How hard each item is to fix.** Items 10–14 are cheap rendering fixes but cannot create arms that the dynamics does not produce. Items 1, 3 and 5 require architectural changes (boundary conditions or geometry, a hydro solver, adaptive resolution), which point toward WebGPU compute.

### Gaps
- Not done in this audit: the isolated-boundary test (Q4), dt- and grid-convergence tests (Q2), a streaming-free Q estimate (Q5), and real-GPU profiling (Q8). These would turn several of the inferences above into verified findings.
