# Resolution, dynamic range, dimensionality and architecture for a real-time "uniform universe to armed spiral" simulator

Reading conventions used throughout:
- **Cited Findings** are taken from sources fetched in this session (mostly arXiv abstracts / ar5iv full text / one PDF text extraction). Where a number came only from a search-engine summary of a paper rather than the paper text itself, it is marked "(via search summary)".
- **Inferences** are this researcher's own arithmetic, derivations or design estimates. They are NOT from the literature unless stated. GPU timing figures in particular are rough estimates and were not benchmarked.
- Cosmology used for my arithmetic: Omega_m = 0.31, h = 0.68, mean matter density = 3.98e10 Msun per comoving Mpc^3.

---

## 1. Scale hierarchy in numbers; force resolution and particle numbers needed for clean spiral arms

### Takeaway
A Milky-Way halo collapses from a patch ~3.6 Mpc across (bounding box 5-7 Mpc) into a disc ~40 kpc across that is ~0.3 kpc thick, so a simulation that honestly contains both needs a linear dynamic range of ~10^4 (to ~0.3-0.4 kpc force resolution) and ideally ~3x10^4 (to ~100 pc). The literature converges on roughly >=10^6 dark-matter particles in the halo and >=10^6 (ideally 3x10^6) disc particles for arms that are not noise-dominated and do not fade; a few 10^5 disc particles still gives arms, but they are stronger, noisier and fade within a few Gyr.

### Cited Findings
**Force resolution / softening**
- Spurious heating of discs by coarse DM particles is nearly independent of softening provided softening <~ disc scale height; the authors recommend softening smaller than the thin molecular disc scale height, i.e. <~ 100 pc, for fully resolved thin discs — [Ludlow et al. 2021, ar5iv full text](https://ar5iv.labs.arxiv.org/html/2105.03561)
- Disc heights are not hard-floored by the softening: TNG50 has 288 pc softening yet star-forming discs a few hundred pc thick, and TNG50 discs are on average ~2x thinner than in the 8x-lower-mass-resolution TNG50-2 (equivalent to TNG100) (via search summary) — [Pillepich et al. 2019](https://arxiv.org/pdf/1902.05553)
- Fujii et al. used Plummer softening 30 pc ("small enough to resolve the typical spiral structures ~100 pc") with a fixed (rigid) spherical halo potential (via search summary of the paper text) — [Fujii et al. 2011](https://arxiv.org/abs/1006.1228)
- Sellwood's razor-thin 2D disc codes use Plummer softening = R/8 (R0/8), "so that forces can be thought of as arising from a disk of thickness epsilon"; Paper II used a 1024x1024 Cartesian grid with R0 = 25 grid units and 5x10^7 particles (via search summary of parameter table) — [Sellwood 2012](https://arxiv.org/abs/1203.0444); [Sellwood 2020](https://arxiv.org/abs/2001.00855)
- In SPH cooling-halo experiments softening was varied 2 kpc -> 50 pc; large softening suppresses bar formation, low mass resolution enhances spiral structure/asymmetries — [Kaufmann et al. 2007](https://arxiv.org/abs/astro-ph/0601115)
- A bar is strong and long-lived only when the softening is small enough to capture the relevant non-axisymmetric modes; low-resolution discs show central bar-like structures and spiral asymmetries that partly disappear as resolution increases — [Mayer, Governato & Kaufmann 2008 review](https://ar5iv.labs.arxiv.org/html/0801.3845)

**Disc (star/gas) particle numbers for spirals**
- With 3x10^6 disc particles (live disc, rigid halo), multi-arm spirals survive >10 Gyr; with 3x10^5, arms grow faster early, raise Toomre Q rapidly and "become faint in several Gyrs". Spirals self-regulate: heating rate scales with arm amplitude squared — [Fujii et al. 2011](https://arxiv.org/abs/1006.1228)
- With 10^8 live disc particles in a rigid Hernquist halo (9.5e11 Msun; disc 1.9e10 Msun = 2% of halo, scale length 3.13 kpc; 5 pc softening) the disc is "essentially featureless" over 2-3 galactic years unless perturbed; 1,000 GMC-like perturbers of ~9.5e5 Msun each then trigger arms that persist after the perturbers are removed. Earlier runs with a few million particles produced spirals from swing-amplified Poisson noise. The halo was made rigid specifically because live-halo particle noise would seed artificial features — [D'Onghia, Vogelsberger & Hernquist 2013, ar5iv](https://ar5iv.labs.arxiv.org/html/1204.0513)
- In Sellwood's Mestel-disc experiments the amplitude of initial non-axisymmetric features scales as N^-1/2 but the final spiral amplitude is independent of N; Paper II concludes no finite N, however large, mimics a perfectly smooth disc (via search summary) — [Sellwood 2012](https://arxiv.org/abs/1203.0444); [Sellwood 2020](https://arxiv.org/abs/2001.00855)
- Swing amplification: critical wavelength lambda_crit = 4 pi^2 G Sigma / kappa^2; gain peaks at X = lambda/lambda_crit ~ 1.5 and exceeds 100 for cold discs (Toomre 1981); number of arms is set by lambda_crit and is inversely proportional to disc mass fraction (Carlberg & Freedman 1985) (via search summary) — [D'Onghia 2015](https://arxiv.org/abs/1507.00724)
- Gas: angular-momentum loss in cooling-halo SPH runs becomes small only near 10^6 gas particles (10-20% loss at 10^6 gas + 10^6 DM; ~50% loss at "typical cosmological" resolution of ~10^4-10^5) — [Kaufmann et al. 2007](https://arxiv.org/abs/astro-ph/0601115)

**Dark-matter particle numbers (halo shot noise heating the disc)**
- Haloes resolved with fewer than ~10^6 DM particles collisionally heat disc stars near the half-mass radius, raising sigma_z by >~10% of V200 in a Hubble time; heating depends on DM particle mass and is largely insensitive to stellar particle mass — [Ludlow et al. 2021](https://arxiv.org/abs/2105.03561)
- Thresholds for a ~10^12 Msun halo over 10 Gyr: Delta sigma_z <~ 0.1 V200 (~16 km/s) needs m_DM <~ 5.9e5 Msun (N200 >~ 1.7e6); Delta sigma_z <~ 5 km/s needs m_DM <~ 5.5e4 Msun (N200 >~ 1.8e7). Over only 2 Gyr the 0.1 V200 threshold relaxes to roughly N200 ~ 3.8e5 — [Ludlow et al. 2021, ar5iv](https://ar5iv.labs.arxiv.org/html/2105.03561)
- Idealised test (V200 = 200 km/s, after 5 Gyr, at R_1/2, initial scale height ~113 pc): N_DM ~ 1.8e6 -> sigma_z x1.5, half-mass height 216 pc; N_DM ~ 5.8e4 -> sigma_z x5.3, height 1.6 kpc; N_DM ~ 1.8e4 -> sigma_z x7, height 3.0 kpc — [Ludlow et al. 2021, ar5iv](https://ar5iv.labs.arxiv.org/html/2105.03561)
- Spurious heating makes discs rounder/more spheroidal, larger, and slower-rotating; haloes with < ~10^6 DM particles are especially prone to spurious morphological evolution, and the centre needs more — [Wilkinson et al. 2023](https://arxiv.org/abs/2208.07623)
- Older rule: >10^5 DM particles per galaxy to keep spurious kinetic-energy gain <10% — [Mayer, Governato & Kaufmann 2008](https://ar5iv.labs.arxiv.org/html/0801.3845)
- Halo inner-profile convergence (Power et al.): the two-body relaxation time must exceed the age of the universe inside the radius of interest; ~3000 enclosed particles at density contrast 10^6, i.e. more than a few x10^6 within the virial radius — [Power et al. 2003](https://arxiv.org/abs/astro-ph/0201544)

**Lagrangian region**
- For a 10^12 h^-1 Msun halo the bounding cuboid of the Lagrangian region is ~3,700x the virial volume, the convex hull ~1,100x, and the smallest 5% of haloes ~740x; the cuboid is ~10x and the convex hull ~3x larger than the minimal mass-equivalent volume — [Oñorbe et al. 2014, ar5iv](https://ar5iv.labs.arxiv.org/html/1305.6923)

### Inferences
- Own arithmetic, mass-equivalent Lagrangian sphere radius R_L = (3M / 4 pi rho_mean)^(1/3): 0.84 Mpc (10^11 Msun), 1.22 Mpc (3x10^11), 1.82 Mpc (10^12), 1.98 Mpc (1.3x10^12). This confirms the "1.5-2 Mpc radius" in the brief. Combining with Oñorbe's factors (cuboid ~10x, hull ~3x the minimal volume), the real, aspherical proto-Milky-Way patch needs a box ~5-7 Mpc comoving on a side to contain it (cube of side 7.2 Mpc for the cuboid; ~4.8 Mpc equivalent for the hull).
- Scale hierarchy table (the galaxy-structure values in rows 3-7 are the standard figures given in the task brief; I could not verify them against Bland-Hawthorn & Gerhard 2016 Table 1 in this session — see Gaps):

| Scale | Size | Ratio to 3.6 Mpc patch |
|---|---|---|
| Lagrangian patch diameter (10^12 Msun) | ~3.6 Mpc comoving (bounding box 5-7 Mpc) | 1 |
| Virial diameter | ~0.4-0.5 Mpc | ~8 |
| Disc diameter (R ~ 20 kpc) | ~40 kpc | ~90 |
| Toomre lambda_crit at R = 8 kpc (own calc: Sigma = 60 Msun/pc^2, kappa = 37 km/s/kpc) | ~7 kpc | ~500 |
| Arm width | ~0.5-1 kpc | ~4,000-7,000 |
| Disc scale height | ~0.3 kpc | ~12,000 |
| Softening for fully thin disc (Ludlow) | <=0.1 kpc | ~36,000 |

- Own reading of the above: the spiral *pattern* scale (lambda_crit of several kpc, arms ~1 kpc wide) is ~10x coarser than the scale height. For a face-on visual simulator the in-plane requirement is "several force-resolution elements per arm width", i.e. force resolution ~0.2-0.4 kpc (Auriga-L4 / TNG50 class, which do show spiral discs), not the <=100 pc needed for a correct vertical structure. That sets the minimum useful dynamic range at ~10^4 per dimension.
- Own synthesis of particle budgets for a demo that runs a few Gyr of disc evolution rather than 10 Gyr: N_DM(halo) ~ 0.5-2x10^6 (Ludlow's 2 Gyr and 10 Gyr 0.1 V200 thresholds), N_disc ~ 0.3-3x10^6 (Fujii's two cases). Below ~10^5 DM particles in the halo the disc is visibly puffed up within a few Gyr (Ludlow's 5.8e4 case: 1.6 kpc thick after 5 Gyr).
- For a *visual* product Fujii's low-N behaviour is partly a feature: 3x10^5 particles give faster-growing, more prominent arms, at the price of fading after several Gyr. D'Onghia's result is the opposite warning: an extremely smooth disc shows nothing unless seeded; a naturally formed disc is lumpy (clumps, satellites, substructure) so seeding is automatic.
- The user's symptom (galaxy "a few tens of cells across", 60% of baryons inside 8 cells, bar plus ring, no arms) matches the documented low-resolution failure mode: over-concentration from angular-momentum loss plus too few force-resolution elements across lambda_crit for swing amplification to operate (8 cells is ~3-4 force-resolution lengths in a PM code). See also section 5 for a 2D-gravity-specific reason.

### Gaps
- I did not retrieve a paper stating an explicit "N cells across an arm" convergence criterion; the >=several-elements-per-arm statement is my inference from softening choices in Fujii/Sellwood/TNG50.
- Milky-Way structural values (virial radius 200-250 kpc, disc scale length ~2.6 kpc, thin-disc scale height ~300 pc) are the standard numbers but the Bland-Hawthorn & Gerhard (2016) abstract page ([arXiv:1602.07702](https://arxiv.org/abs/1602.07702)) contains no numbers and I did not open the full table.
- Baba et al. (dynamic/transient arms with gas) and Ludlow et al. 2019/2023 were not fetched; only the 2021 paper and Wilkinson 2023 were read.
- All relaxation/heating thresholds are for 3D 1/r^2 gravity. I found no equivalent study for 2D (log-potential) gravity, where the relaxation scaling differs.

---

## 2. What resolution cosmological zooms needed before producing convincing spiral discs

### Takeaway
1990s runs with ~4,000 gas + 4,000 DM particles and 1-3 kpc softening already produced a rotating disc + bulge, but far too concentrated and with no resolved arm structure; convincing late-type spirals arrived with ~10^7 particles in the halo and ~120 pc force resolution (Eris, 2011). Today's zoom suites sit at m_baryon ~ 7x10^3 to 5x10^4 Msun, m_DM ~ 4x10^4 to 3x10^5 Msun, softening 30-370 pc; large boxes at m_DM >~ 10^6 Msun are stated to be unable to hold thin discs.

### Cited Findings
| Simulation | m_baryon (Msun) | m_DM (Msun) | Softening | Notes | Source |
|---|---|---|---|---|---|
| Steinmetz & Müller 1995 | 8e11 total in 4,000 gas + 4,000 DM; ~30,000 stars form | (same) | 3 kpc DM / 1.5 kpc gas / 1 kpc stars | Sb-like disc + bulge; converged only to ~1-2 kpc | [astro-ph/9407066](https://arxiv.org/abs/astro-ph/9407066) |
| Eris (2011) | 2e4 (gas) | 9.8e4 | 120 pc (one later paper quotes 124 pc) | Mvir = 7.9e11; 18.6M particles in Rvir (7.0M DM, 3.0M gas, 8.6M stars); thin disc, scale length 2.5 kpc | [Guedes et al. 2011](https://arxiv.org/abs/1103.6030); particle masses via [arXiv:1308.1703](https://arxiv.org/pdf/1308.1703) (search summary) |
| Auriga L4 (30 haloes) | ~5e4 | ~3e5 | 369 pc | disc-dominated galaxies with realistic sizes/rotation curves | [Grand et al. 2017](https://arxiv.org/abs/1610.01159); level numbers via [Auriga Streams I](https://arxiv.org/pdf/2410.09144) (search summary) |
| Auriga L3 (6 haloes) | ~6.7e3 | (8x lower than L4) | ~185 pc | | same |
| Auriga L2 (1 halo) | ~8.5e2 | | 94 pc | | same |
| FIRE-2 Latte m12i | ~7e3 (low-res version 5.6e4) | not confirmed | DM 30-40 pc; gas adaptive (min ~1.4 pc) | convergence conditional on resolving Toomre masses | [Hopkins et al. 2018](https://arxiv.org/abs/1702.06148) (search summary) |
| TNG50 | 8.5e4 | 4.5e5 | 288 pc | discs a few hundred pc thick; "near" Ludlow's 0.1 V200 heating level | [Pillepich et al. 2019](https://arxiv.org/pdf/1902.05553) |
| TNG100 | 1.4e6 | 7.5e6 | 738 pc | discs ~2x thicker than TNG50 | same (search summary) |
| NewHorizon | 1.3e4 (stars) | 1.2e6 | 34 pc (AMR) | zoom sphere radius 10 comoving Mpc in the 142 Mpc Horizon-AGN box | [Dubois et al. 2021](https://arxiv.org/abs/2009.10578) (search summary) |

- Ludlow et al. classify: large-volume runs (EAGLE, Illustris, TNG300/100, Horizon-AGN, New Horizon, Magneticum, Simba), all with m_DM >~ 10^6 Msun, are expected to suffer spurious heating and generally cannot resolve cool thin discs in MW-mass haloes; zooms (Auriga, Eris, Apostle, FIRE/Latte, Elvis, CLUES, Hestia) mostly can at the 0.1 V200 level, and struggle at the 0.03 V200 level — [Ludlow et al. 2021, ar5iv](https://ar5iv.labs.arxiv.org/html/2105.03561)
- Steinmetz & Müller's galaxy: stellar exponential disc scale length ~5.5 kpc plus bulge (disc:bulge 3:1); 50% of stellar mass within ~0.8 kpc of the plane but 95% only within ~5 kpc; half of the 30,000 stars lie inside a 5 kpc sphere; rotation curve peaks at ~250 km/s inside 4 kpc; gas disc thickness ~ one softening length; the authors call the over-compact bulge an artefact of limited resolution — [Steinmetz & Müller 1995](https://arxiv.org/abs/astro-ph/9407066)
- Mayer et al.: cosmological runs with a few x10^5 baryonic + DM particles per galaxy give stellar discs of realistic size; >10^6 per galaxy gives gas discs extending beyond the stars; rotation curves flatten progressively from ~10^4 to ~10^5 to ~10^6 particles; when the bulge forms the progenitors have only a few thousand particles — [Mayer, Governato & Kaufmann 2008](https://ar5iv.labs.arxiv.org/html/0801.3845)
- FIRE-2 criterion: results are robust provided (1) Toomre masses are resolved, (2) feedback coupling is conservative, (3) individual supernovae are time-resolved — [Hopkins et al. 2018](https://arxiv.org/abs/1702.06148)

### Inferences
- Reading across the table: the transition from "disc + over-massive bulge, no clean arms" to "recognisable spiral" happens roughly between (softening ~1 kpc, ~10^4 particles) and (softening ~0.3-0.4 kpc, >~10^6 DM + >~10^6 baryon particles per halo). Auriga L4 / TNG50 is the lowest-resolution class for which I can cite thin, disc-dominated galaxies; I would treat softening <= ~0.4 kpc, m_DM <= ~5x10^5 Msun and N_baryon(disc) >= ~10^6 as the practical floor for a convincing armed disc in 3D.
- A consumer GPU can advance 2-6 million particles per frame, which is within a factor ~3-5 of Eris's 18.6M-in-Rvir and comparable to Auriga L4. Particle count is therefore not the blocker; force dynamic range (section 4) and dissipation physics are.

### Gaps
- No source fetched states "the lowest resolution at which spiral arms were demonstrated in a cosmological run". Governato et al. 2004/2007, Agertz et al. 2011, Aquarius and Via Lactea were not fetched.
- Auriga "level 5" was not found in any fetched source (results mention levels 2-4). Aumer & White use Aquarius "level 5" DM haloes (m_DM ~ 3x10^6 Msun, softening 685 pc) — [Aumer & White 2013](https://arxiv.org/abs/1203.1190) — which may be the origin of the "level 5" reference.
- Latte's exact m_DM (3.5e4 Msun in the brief) and star softening were not confirmed.
- Katz & Gunn (1991) and Katz (1992) particle counts were not retrieved directly; Steinmetz & Müller say that IC style allows "up to a few 10^4 particles per galaxy" versus "several hundreds or at most a few thousands" for the true cosmological runs of the time.

---

## 3. Zoom-in technique and how a real-time version could work

### Takeaway
Zooming is the standard, physically honest way to bridge the gap: keep the whole box but put small-mass particles only in the Lagrangian patch that will become the galaxy, with shells of progressively heavier particles carrying the tidal field. For a procedurally seeded simulator this can be done deterministically (same noise, refined in the patch), so a "coarse pathfinder pass, then refined re-run" or an always-on nested-grid hierarchy centred on the target peak are both viable.

### Cited Findings
- MUSIC generates multi-level ICs by convolving Gaussian white noise with a real-space transfer-function kernel on nested grids, solving for displacements/velocities with an adaptive multigrid (optionally hybrid FFT) Poisson solver in 1LPT or 2LPT; RMS errors ~10^-4 in the refinement region; resimulated halo properties agree at the per-cent level — [Hahn & Abel 2011](https://arxiv.org/abs/1103.6031)
- To avoid contamination the Lagrange volume must grow with the resolution contrast. Rule: trace back particles within R_tb = (1.5 x Delta_res + 1) R_vir (cuboid) where each Delta_res step is a factor 8 in particle mass, tested for Delta_res = 0-4; convex-hull selection needs 40-50% fewer particles — [Oñorbe et al. 2014, ar5iv](https://ar5iv.labs.arxiv.org/html/1305.6923)
- One buffer zone per factor-8 mass step is recommended; jumps of more than one step (factor >= 64 in mass) were problematic; the parent box should have at least 128^3 effective resolution; do not select haloes with fewer than ~500 particles in the parent run — [Oñorbe et al. 2014, ar5iv](https://ar5iv.labs.arxiv.org/html/1305.6923)
- DM-only halo properties are unaffected if contamination is <~2% of the mass within R_vir; with gas, 5% contamination lowered the baryon fraction ~5% and low-resolution DM particles act as gas sinks — [Oñorbe et al. 2014, ar5iv](https://ar5iv.labs.arxiv.org/html/1305.6923)
- Lagrange volume is uncorrelated with spin, concentration, formation time or shape, so one may deliberately pick haloes with small (cheap) Lagrange volumes without biasing the galaxy — [Oñorbe et al. 2014](https://arxiv.org/abs/1305.6923)
- Starting redshifts used were z ~ 23-46 depending on resolution — [Oñorbe et al. 2014, ar5iv](https://ar5iv.labs.arxiv.org/html/1305.6923)
- The tidal field physically matters because angular momentum is induced by the traceless (shear) part of the tidal tensor, not by rotation; a spherical patch acquires none in linear theory — [Steinmetz & Müller 1995](https://arxiv.org/abs/astro-ph/9407066)

### Inferences
- Real-time zoom variants, in increasing order of engineering effort (all my own design suggestions):
  1. **Peak-centred nested static grids ("pre-zoomed")**. Because the ICs are generated from a seed, pick the target before starting: smooth the linear field on the Lagrangian mass scale, choose the highest (or a suitably isolated) peak, recentre the periodic box on it, and lay down nested grids and nested particle masses around it. No pathfinder run is needed; the viewer watches one continuous run. This is zoom-in in everything but name.
  2. **Two-pass**: run the coarse box quickly (hidden, or shown as a fast "survey" prologue), find the biggest halo, trace its particles back to the ICs, regenerate with the same phases plus extra small-scale modes inside the convex hull (MUSIC-style), then run the real thing. More faithful (the selection uses the actual non-linear outcome), costs one extra coarse run (a 256^2 or 128^3 PM run of ~500 steps is a few seconds).
  3. **Moving/adaptive nested grids** that follow the centre of mass of the high-resolution particles as the halo drifts and contracts (the finest grid shrinks in comoving size as the object collapses). In 2D this is cheap and removes the need for the peak to stay centred.
  4. **On-the-fly particle splitting** inside the finest grid. I would avoid it: splitting collisionless particles after shell crossing injects noise into phase space, and Oñorbe's contamination results show how sensitive the gas is to heavy intruders.
- Oñorbe's "one buffer per factor 8 in mass" translates to a refinement factor of 2 in length per nested level in 3D (and factor 2 in length = factor 4 in mass in 2D). Factor-4 linear jumps between levels are cheaper but are exactly the ">= 64x mass jump" regime the paper flags; they may still be acceptable visually if heavy particles never reach the disc.
- Contamination guidance for a demo: make the high-resolution patch the convex hull of the proto-halo plus a margin (R_tb ~ 2.5 R_vir for one level of contrast, 4 R_vir for two), and render heavy particles dimly or not at all.

### Gaps
- Katz & White (1993) and the Angulo & Hahn (2022) review were not fetched.
- I found no published or open-source example of a real-time or browser-based zoom-in (multi-mass or nested-grid) cosmological simulation; the variants above are untested proposals.
- Constrained realisations (Hoffman-Ribak) for placing a peak of chosen height/shear at the box centre were not researched in this session; I believe the method is standard but have no fetched source.

---

## 4. Uniform-mesh PM limits and the honesty of a small "one proto-galaxy patch" box

### Takeaway
A single uniform mesh cannot hold both the proto-galaxy patch and a resolved disc at interactive cost: with 512^2 cells the box may be only ~100-200 kpc if the disc is to span 100-200 cells, whereas the patch needs ~4-7 Mpc; closing that gap on one mesh needs ~8,000-16,000 cells per side. A 2-4 Mpc periodic box is a legitimate "one galaxy from a nearly uniform patch" framing, but it is not a universe: it lacks all longer modes, the box itself goes non-linear, and periodic images replace the real tidal field.

### Cited Findings
- A finite box drops all modes longer than the box; the box required for LCDM at high redshift "is much larger than is typically used"; finite-box effects alter the correlation function even on scales much smaller than the box and reduce the abundance of massive haloes; the effect is larger for spectra with more large-scale power — [Bagla & Ray 2005](https://arxiv.org/abs/astro-ph/0410373)
- Removing large-scale power can change the properties of an individual halo significantly, while the statistical distribution of internal halo properties stays largely unchanged — [Power & Knebe 2006](https://arxiv.org/abs/astro-ph/0512281)
- Zoom parent boxes used in practice range from 5 to 900 h^-1 Mpc — [Oñorbe et al. 2014, ar5iv](https://ar5iv.labs.arxiv.org/html/1305.6923)
- PM forces are artificially softened below the grid scale and FFT PM is intrinsically periodic — [Reusser, "Particle-Mesh Gravity in WebGPU"](https://rreusser.github.io/notebooks/particle-mesh-gravity)

### Inferences
- Own arithmetic. Requirement "disc diameter 40 kpc spans >=100 (>=200) cells" means cell <= 0.4 (0.2) kpc, so the maximum box is:

| Mesh | Max box for 100 cells across disc | for 200 cells |
|---|---|---|
| 512^2 (2D) | 205 kpc | 102 kpc |
| 1024^2 | 410 kpc | 205 kpc |
| 2048^2 | 0.82 Mpc | 0.41 Mpc |
| 4096^2 | 1.6 Mpc | 0.82 Mpc |
| 8192^2 | 3.3 Mpc | 1.6 Mpc |
| 16384^2 | 6.6 Mpc | 3.3 Mpc |
| 256^3 (3D) | 102 kpc | 51 kpc |
| 512^3 | 205 kpc | 102 kpc |

  Note that the effective PM force resolution is ~2 cells (textbook rule of thumb, not sourced this session), so "100 cells across the disc" is only ~50 force-resolution elements, and a comoving mesh loses physical resolution as the scale factor grows (physical cell = a x comoving cell).
- So with a single 512^2 or 1024^2 mesh the box is smaller than the halo's own virial diameter: "the universe" cannot even contain the halo, let alone its Lagrangian patch. Conversely, if the user's 512^2 box is interpreted as a ~4 Mpc patch, a cell is ~8 kpc and a 40 kpc disc is 5 cells: exactly the "blob that becomes a bar" regime.
- A single-mesh solution exists only in 2D and only at ~8192^2-16384^2 (67-268 million cells; 0.5-2.1 GB per complex float32 field). My rough estimate is that such an FFT takes of order 0.1-1 s on a mid-range GPU, i.e. not real time. Nested grids reach the same effective resolution for the cost of a single ~1024^2 transform (section 7).
- Is the small-box framing honest? My assessment:
  - Honest: "a 4-8 Mpc comoving patch of near-uniform matter with small Gaussian ripples collapses, under its own gravity plus expansion, into one dominant galaxy and a few satellites." Nothing is hand-placed; filaments, mergers, tidal spin-up and the disc all emerge.
  - Not honest: calling it "the universe" or implying the web shown is statistically representative. In a 4 Mpc box the fundamental mode itself goes non-linear well before z = 0 (rms fluctuation on 2 Mpc scales exceeds 1), so the final state is one halo interacting with its own periodic images on a square/cubic lattice.
  - Mitigations: (i) use a box of at least ~2x the patch size (6-8 Mpc) so images are >=1.5 patch-diameters away, filling the rest with coarse particles; (ii) stop or slow the cosmological clock once the disc is established and continue in physical coordinates; (iii) optionally impose an analytic external tidal (shear) tensor to stand in for modes longer than the box, which is what generates spin in linear theory; (iv) choose the DC overdensity of the box deliberately (a slightly overdense "separate universe") so collapse time is controllable.
- A milder cheat that preserves naturalness: target a smaller galaxy. R_L scales as M^(1/3), so an M33-like 3x10^11 Msun halo needs a patch of 2.4 Mpc diameter and the disc/patch ratio improves only modestly (~1.5x). Scale-free presentation (no kpc labels) is probably the better lever.

### Gaps
- No quantitative study was found of how well a single halo forms in a periodic box only 1-2 Lagrangian diameters across (lattice-image tides, suppressed late infall).
- "Separate-universe" DC-mode treatments and analytic external tidal fields (e.g. Sirko 2005; Gnedin et al. 2011; Schmidt et al. 2018) were not fetched; cited from memory only.
- The PM "force resolution ~2 cells" rule and my FFT timing estimates are unsourced/unbenchmarked.

---

## 5. 2D versus 3D

### Takeaway
A strictly 2D (infinite-rod, log-potential) universe is a legitimate research tool for the cosmic web and gives hierarchical clustering and haloes, but its gravity lacks the scale-dependent thin-disc term that drives swing-amplified spirals, and in an expanding background its haloes do not stay fixed in physical size. The best realism-per-cost for a face-on spiral is "2.5D": particles in a plane with the 3D thin-sheet force law for the disc (Sellwood-style, softening standing in for thickness) inside a dominant, dynamically hot halo; full 3D buys correct haloes, thickness, warps and edge-on views at roughly 10-50x the per-step cost.

### Cited Findings
- 2D cosmological N-body is established practice for extending dynamic range: the system is modelled as infinite parallel "needles" in a 3D expanding (Einstein-de Sitter) universe, clustering in the orthogonal plane with a 1/r force (log potential) — [Bagla, Engineer & Padmanabhan 1998](https://arxiv.org/abs/astro-ph/9707330); [Ray, Bagla & Padmanabhan 2005, ar5iv](https://ar5iv.labs.arxiv.org/html/astro-ph/0410041)
- Research-grade 2D runs used 2048^2 particles on a 2048^2 TreePM grid, checked against 4096^2 PM runs, with softening >= 0.2 mean inter-particle separations — [Ray, Bagla & Padmanabhan 2005, ar5iv](https://ar5iv.labs.arxiv.org/html/astro-ph/0410041)
- In 2D there is no stable clustering: the pair-velocity ratio saturates near h ~ 0.45 instead of 1; 2D haloes are near virial equilibrium (kinetic energy scales with mass squared) but show no universal profile (inner slopes 0.4-1.6, ~75% of candidates rejected as unrelaxed) — [Ray, Bagla & Padmanabhan 2005, ar5iv](https://ar5iv.labs.arxiv.org/html/astro-ph/0410041)
- Razor-thin 2D disc codes with 3D forces are the classic tool for spiral dynamics: Sellwood's polar-grid and 1024^2 Cartesian-grid codes with Plummer softening R0/8 representing disc thickness, a half-mass Mestel disc in a rigid halo, 5x10^7 particles — [Sellwood 2012](https://arxiv.org/abs/1203.0444); [Sellwood 2020](https://arxiv.org/abs/2001.00855)
- A rigid halo is used even in 10^8-particle 3D spiral experiments to stop halo shot noise seeding arms — [D'Onghia et al. 2013, ar5iv](https://ar5iv.labs.arxiv.org/html/1204.0513)
- Swing amplification depends on lambda_crit = 4 pi^2 G Sigma / kappa^2, which exists because a thin sheet's self-gravity term scales with wavenumber — [D'Onghia 2015](https://arxiv.org/abs/1507.00724)
- Existing browser demos: a 2D WebGPU PM solver (FFT Poisson, CIC, leapfrog, periodic, random uniform ICs; no grid size or frame rate published) — [Reusser](https://rreusser.github.io/notebooks/particle-mesh-gravity)

### Inferences
All of the following are my own derivations/estimates and should be treated as hypotheses to test, not literature results.
- **Why a pure 2D-gravity disc resists spiral arms.** For 2D (rod) gravity the circular speed is v_c^2 = 2 G mu(<r) and the epicyclic frequency is kappa^2 = 4 pi G rho_tot + 2 Omega^2. The local dispersion relation of a rotating sheet is omega^2 = kappa^2 - 4 pi G rho_disc + c^2 k^2: the gravity term has no k-dependence (it is the 3D Jeans term), unlike the razor-thin 3D case where it is 2 pi G Sigma |k|. Substituting kappa^2 gives omega^2 = 2 Omega^2 + 4 pi G rho_halo + c^2 k^2 > 0, so there is no axisymmetric (Toomre) instability at any wavelength and no preferred lambda_crit. Inserting the same term in the shearing-sheet "spring rate" (formula recalled from Goldreich & Lynden-Bell / Julian & Toomre, not re-fetched) the minimum over the swing is (2/3) Omega^2 + 4 pi G rho_halo > 0, so linear swing amplification never gets a negative spring rate. Global bar modes, rings at resonances and kinematic/tidal arms are not excluded by this local argument, which is consistent with the user seeing "a bar with a ring, never spiral arms" in 2D Poisson gravity. (Arms seen in the user's hand-built spinning halo may be material or kinematic rather than swing-amplified; worth testing by checking whether they wind up at the shear rate.)
- **Halo role in 2D.** In rod gravity the rotation curve is automatically flat outside any mass concentration (v_c^2 = 2 G mu), so the halo is not needed for flat rotation curves; its remaining job is to dilute the disc's self-gravity so the m = 2 bar mode does not dominate. A hot (pressure-supported) in-plane DM component does this. The 2D virial theorem fixes kinetic energy by mass per unit length alone (consistent with the K-M^2 relation Ray et al. report), so baryon contraction cannot raise rotation speeds.
- **Tidal spin-up in 2D.** Tidal torque still works in 2D (a non-circular proto-halo patch misaligned with the 2x2 tidal shear tensor acquires L_z), so spin arises naturally. The 2D spin-parameter distribution is unknown to me.
- **Why 2D haloes "puff up" in an expanding box.** In the needles-in-3D-EdS model the mass per unit physical length of a collapsed cylinder dilutes as 1/a, so v_c^2 falls as 1/a and, by adiabatic invariance (r v = const), the physical radius grows as a^(1/2). That predicts h = 0.5, close to the measured h ~ 0.45. Practical consequence: a 2D disc formed in comoving coordinates slowly loosens unless expansion is switched off (or decoupled) once the halo has collapsed.
- **Recommended "2.5D" force law (design proposal).** Keep the 2D FFT mesh but use two Green's functions: DM-DM and DM-baryon via -4 pi G / k^2 (rods; gives the cosmic web and a cylindrical halo), baryon-baryon via -2 pi G exp(-|k| eps) / |k| (razor-thin sheet with thickness-softening eps ~ 0.1-0.3 kpc, as in Sellwood's codes). Geometrically this is a thin disc in the mid-plane of a z-elongated halo. It restores lambda_crit and swing amplification for the disc at zero extra FFT cost beyond one more inverse transform. Caveat: the cross term must be applied symmetrically to conserve momentum; the mixed model is not derivable from a single 3D mass distribution exactly.
- **Cost of full 3D at fixed budget (own arithmetic).** Memory per complex float32 field: 256^3 = 134 MB, 512^3 = 1.07 GB (versus 8 MB for 1024^2). A 256^3 FFT is ~16x the work of a 1024^2 FFT; a 512^3 is ~128x. Particle storage is not limiting (4M particles x 32 bytes = 128 MB). 3D also needs DM particle numbers set by Ludlow's criterion (>=10^6 in the halo), whereas a 2.5D model with a smooth/hot halo sidesteps disc heating by halo shot noise in the vertical direction altogether.
- **What 3D buys:** an NFW-like halo with the right concentration and a rotation curve that depends on real baryon contraction; vertical structure (thin/thick disc, bar buckling, warps, satellites on inclined orbits); free camera including edge-on views; correct tidal-torque statistics. For a face-on "wow" shot the gain is modest; for credibility with astronomers it is large.

### Gaps
- I found no literature on galaxy-disc (as opposed to halo/web) dynamics in strictly 2D rod gravity, so the stability argument above is unverified by any source.
- I found no study of a "sheet universe" (planar particles with 3D forces from the start) as a cosmological toy, nor of the mixed-kernel scheme proposed above.
- No pedagogical 2D cosmological PM demo with published performance numbers was found; the one WebGPU notebook located gives none.

---

## 6. Time budget

### Takeaway
A session budget of ~10^4 steps (60 steps/s for ~3 minutes) is enough: roughly 1-2 thousand steps of comoving, log-a stepping take the patch from near-uniform to a collapsed halo, and the remaining ~8 thousand steps at ~0.5 Myr cover ~4 Gyr (~18 solar-radius rotations) of disc evolution at ~0.25 kpc resolution. Historical runs confirm the order of magnitude: a full z = 25 to 0 galaxy at 1 kpc softening took 1,300 system steps and 60,000 smallest-bin steps.

### Cited Findings
- Steinmetz & Müller: start z = 25, turnaround z ~ 5.5, first non-linear peaks at z ~ 10; 1,300 system steps of 10^7 yr and 60,000 steps on the smallest individual time bin; about two-thirds of the steps were spent on the quasi-stationary z = 1 to 0 phase; individual particle time steps in a hierarchy of bins — [Steinmetz & Müller 1995](https://arxiv.org/abs/astro-ph/9407066)
- Fujii: spirals maintained for "several tens of rotations"; with 3x10^5 particles arms fade within several Gyr — [Fujii et al. 2011](https://arxiv.org/abs/1006.1228)
- D'Onghia: perturbers need to act for >~15-25 Myr to trigger arms; 2.5 Myr is too short — [D'Onghia et al. 2013, ar5iv](https://ar5iv.labs.arxiv.org/html/1204.0513)
- Power et al.: the time step must be much shorter than the local orbital time and accelerations should not exceed a softening-defined characteristic acceleration — [Power et al. 2003](https://arxiv.org/abs/astro-ph/0201544)
- Ludlow: integration time matters for spurious heating (the N_DM threshold at 2 Gyr is ~4x lower than at 10 Gyr) — [Ludlow et al. 2021, ar5iv](https://ar5iv.labs.arxiv.org/html/2105.03561)

### Inferences
Own arithmetic throughout.
- Orbital periods for a flat 220 km/s rotation curve: 223 Myr at 8 kpc, 56 Myr at 2 kpc, ~15 Myr at 0.5 kpc. Halo dynamical time R_vir/V_vir ~ 1.6 Gyr.
- Step-size limit in a PM code: a particle should cross at most about half a cell per step. Finest cell 0.24 kpc and 250 km/s gives dt <~ 0.47 Myr; cell 0.12 kpc gives ~0.23 Myr.
- Budget at 60 fps: 3 minutes = 10,800 frames; 5 minutes = 18,000. With one fine step per frame: 10^4 steps x 0.47 Myr = 4.7 Gyr of disc-phase evolution = ~21 rotations at 8 kpc and ~80 at 2 kpc, which is enough for arms to form, wind, dissolve and recur several times.
- Pre-disc phase: stepping uniformly in ln a from z = 50 to z = 2 (ln ratio 2.8) with d ln a = 0.002-0.003 is ~1,000-1,400 steps; this phase is limited by expansion and collapse times, not by orbital times, because nothing is dense yet.
- Therefore "time-lapse acceleration" falls out naturally: simulated time per frame is large early (tens of Myr per frame at high z) and small late (0.5 Myr per frame). A visible, honest clock (redshift / Gyr) should show this.
- Hierarchical steps: with nested grids, sub-cycle by level (finest every frame, each coarser level every 2nd/4th/8th frame). With 4 levels at refinement 4 the three coarse levels then cost <~35% extra instead of 300%.
- Comoving time variables (kick/drift factors integrated in a, as in standard cosmological leapfrogs) keep the early phase to ~10^3 steps; after the halo virialises, physical coordinates with fixed dt are simpler and avoid the 2D "adiabatic loosening" noted in section 5.
- If the viewer must see everything in ~60-90 s instead, the disc phase shrinks to ~1.5-2 Gyr (7-9 rotations): still enough for arms (Fujii's low-N arms develop within the first Gyr or so), and it relaxes the DM-noise requirement toward Ludlow's 2 Gyr figure (N200 ~ 4x10^5).

### Gaps
- No fetched source gives a quantitative timestep criterion for PM codes (the half-cell rule is standard practice, unsourced here), nor step counts for modern zooms.
- Disc settling time after the last major merger was not researched; in real zooms discs typically settle after z ~ 1-2 (from memory, unsourced).

---

## 7. Hybrid / staged strategies, how natural each is, and concrete numeric architectures

### Takeaway
The best realism-per-cost option that still shows a continuous, un-cut transition is a peak-centred periodic box of ~6-8 Mpc resolved with nested PM grids and nested particle masses (a real-time zoom), run either in 2.5D in the browser or in 3D natively. The classic isolated "rotating perturbed top-hat" is the cheapest route to a disc and is physically motivated, but its spin is put in by hand and it was historically over-concentrated at low resolution; rigid-halo and "cool the gas inside a pre-formed halo" shortcuts give the cleanest arms but drop the uniform-to-galaxy story.

### Cited Findings
- (b) Katz & Gunn-style ICs: an isolated sphere with CDM small-scale fluctuations, set into rigid rotation with spin parameter ~0.08 to mimic the effect of longer-wavelength modes, slightly overdense to guarantee collapse. Physically motivated (density enhancement = trace of the tidal tensor; rotation stands in for the shear part) but with three stated inconsistencies: shear is not rotation, a spherical volume acquires no angular momentum in linear theory, and mass exchange across the boundary (important at low z) is neglected. Results "agree quite well" with runs using realistic boundary conditions — [Steinmetz & Müller 1995](https://arxiv.org/abs/astro-ph/9407066)
- Concrete numbers for (b): z_start = 25; M = 8x10^11 Msun; radius 50 kpc physical (= 0.65/h Mpc comoving); spin 0.08; initial overdensity ~0.27; particles displaced from a grid with Zel'dovich velocities; 4,000 gas + 4,000 DM; softening 3/1.5/1 kpc; turnaround z ~ 5.5; ~30,000 stars formed; ~150 h on a SPARC 10 + GRAPE — [Steinmetz & Müller 1995](https://arxiv.org/abs/astro-ph/9407066)
- In that era, true cosmological-boundary runs (regions a few Mpc in comoving radius, >10^13 Msun) could afford only hundreds to a few thousand particles per galaxy, versus up to a few 10^4 for the isolated-sphere ICs — [Steinmetz & Müller 1995](https://arxiv.org/abs/astro-ph/9407066); original method: [Katz & Gunn 1991](https://ui.adsabs.harvard.edu/abs/1991ApJ...377..365K/abstract)
- (f) Cooling-halo ICs: equilibrium halo with rotating hot gas; 10^4-10^6 particles; softening 2 kpc-50 pc; gas loses ~50% of its angular momentum at low resolution and 10-20% at 10^6 + 10^6; even then no pure exponential disc — [Kaufmann et al. 2007](https://arxiv.org/abs/astro-ph/0601115)
- (f) Typical isolated-model parameters: spin ~0.035, baryon fraction ~0.17 gives a massive disc that goes bar-unstable; a low baryon fraction gives a bulgeless M33-like disc; isolated runs with poor resolution or thermal floors form a dense ~10^9 Msun central clump within a few hundred pc — [Mayer, Governato & Kaufmann 2008](https://ar5iv.labs.arxiv.org/html/0801.3845)
- (f, hybrid) Aumer & White insert rotating hot-gas spheres at z = 1.3 into cosmological DM-only zoom haloes (m_DM ~ 3x10^6 Msun, softening 685 pc) and let them cool with an adjustable cooling function; outcome depends strongly on the gas spin orientation relative to the halo; even these simple ICs produce strong bars, dominant bulges, misaligned rings and counter-rotating components — [Aumer & White 2013](https://arxiv.org/abs/1203.1190)
- (e) Rigid/analytic halo with live disc is the standard for clean spiral studies (Fujii: 3x10^6 particles, rigid halo; D'Onghia: 10^8 particles, rigid Hernquist halo) — [Fujii et al. 2011](https://arxiv.org/abs/1006.1228); [D'Onghia et al. 2013, ar5iv](https://ar5iv.labs.arxiv.org/html/1204.0513)
- (d) Zoom: see section 3 — [Oñorbe et al. 2014](https://arxiv.org/abs/1305.6923); [Hahn & Abel 2011](https://arxiv.org/abs/1103.6031)

### Inferences
**Ranking for a visual simulator (my judgement):**

| Strategy | Naturalness | Cost | Shows uniform -> web -> galaxy continuously? | Arm quality | Verdict |
|---|---|---|---|---|---|
| (a) Uniform full box | highest | impossible at needed range (section 4) | yes | none (unresolved) | current state; dead end |
| (b) Isolated rotating perturbed top-hat | medium: spin and overdensity imposed; sub-structure natural | lowest | partly (no web, but clumpy hierarchical collapse) | good if >=10^6 particles and softening <=0.3 kpc | best fallback / integrated-GPU mode |
| (c) Constrained peak in small periodic box | high (a legitimate Gaussian realisation, conditioned) | low | yes | as (d) | use to choose the seed for (d) |
| (d) Zoom (nested grids + multi-mass) | high: same physics, non-uniform sampling only | moderate | yes | good | recommended primary |
| (e) Rigid/growing analytic halo + live baryons | low: halo is scripted | low | no (halo never "forms") | best, cleanest | use only as blend-in or stabiliser |
| (f) N-body halo, then cool gas inside it | medium-high if the gas is there from the start; medium if inserted | moderate | yes if gas is co-evolved | good, but bars/rings common (Aumer & White) | this is effectively (d) + dissipation |

**Architecture A: browser (WebGPU), 2.5D nested-grid zoom. Evidence-based inputs: Oñorbe volumes, Ludlow/Fujii/Kaufmann particle thresholds, Sellwood softening practice. Everything else is my estimate.**
- Box: periodic, 8 Mpc comoving, recentred on a chosen peak of the seeded Gaussian field (smoothed at R_L ~ 1.5-1.8 Mpc).
- Grids: 4 nested levels of 512^2 each, refinement factor 4: 8 Mpc (cell 15.6 kpc), 2 Mpc (3.9 kpc), 0.5 Mpc (0.98 kpc), 125 kpc (0.244 kpc). Effective uniform resolution 32,768^2; total cells 1.05M = the FFT cost of one 1024^2 mesh. Disc of 40 kpc spans ~164 finest cells; lambda_crit ~7 kpc spans ~29 cells. Conservative alternative that respects Oñorbe's one-buffer-per-step rule: 7 levels at refinement 2 (same finest cell; ~1.75x the cost).
- On discrete GPUs: use 1024^2 per level (finest cell 0.122 kpc; disc ~330 cells) at ~4x the FFT cost.
- Sub-levels need non-periodic boundary conditions: take boundary potential from the parent level (or solve the parent's long-range part and only the short-range residual on the child, TreePM-style split).
- Force law: DM via 2D Poisson kernel; baryon self-gravity via thin-sheet kernel with thickness softening ~0.25 kpc (section 5).
- Particles: high-resolution patch = convex hull of the proto-halo (radius ~2-2.5 Mpc, ~20-30% of box area): 1.5-2M DM + 1-2M baryon particles; outside it ~0.25M coarse DM particles of 16x the mass (one 4x-linear step) carrying the tidal field. Total ~3-4M particles (~100-130 MB).
- Steps: ~1,200 log-a steps to z ~ 2, then ~8,000-9,000 steps at ~0.45 Myr (~4 Gyr of disc evolution); coarse levels sub-cycled 1:4:16.
- Integrated GPUs: drop to 4 levels of 256^2 (8 Mpc, 2 Mpc, 0.5 Mpc, 125 kpc; finest cell 0.49 kpc, disc ~82 cells across) and ~1M particles. A 0.49 kpc cell is somewhat coarser than Auriga-L4's 369 pc softening, so arms should still appear but more coarsely; adding a fifth 256^2 level of ~60 kpc (cell 0.24 kpc) restores the finer resolution for ~25% more FFT work.

**Architecture B: native or high-end WebGPU, full 3D nested PM zoom. Same evidence base; cost figures are my unbenchmarked estimates.**
- Box: periodic, 6 Mpc comoving, peak-centred.
- Grids: 128^3 levels at 6 Mpc (cell 47 kpc), 1.5 Mpc (11.7 kpc), 375 kpc (2.9 kpc), plus a 256^3 finest level of 80-94 kpc (cell 0.31-0.37 kpc). Disc ~110-130 cells across; vertical structure only marginally resolved (thickness ~2 cells ~0.7 kpc, comparable to TNG100 softening), so edge-on views will look puffy. Memory ~0.5-1 GB for fields. A second 256^3 level at ~40 kpc (cell 0.16 kpc) on 12 GB cards would bring the disc to Auriga-L3-like softening.
- Particles: 2M high-resolution DM (halo N200 >= ~10^6, Ludlow 0.1 V200 criterion over ~5-10 Gyr) + 1.5-2M baryon + 0.3M coarse DM in two mass tiers (8x, 64x). Total ~4-4.5M.
- Steps: as A, ~10^4. My estimate is ~15-40 steps/s natively (vendor FFT) and ~3-10 steps/s in WebGPU compute shaders on a mid-range discrete GPU, i.e. a 5-15 minute native session or "near-real-time" in the browser.
- Requires a dissipative baryon model (cooling or an isothermal/sticky-gas equivalent); without dissipation no thin disc forms in 3D regardless of resolution. This is outside the scope of these notes but is a hard dependency.

**Architecture C: fallback / low-end, isolated rotating perturbed patch (Katz & Gunn style), 2.5D or 3D.**
- Sphere (3D) or disc-shaped patch (2.5D) of radius ~1.8 Mpc comoving-equivalent, overdensity chosen for turnaround at z ~ 2-5, solid-body spin parameter 0.04-0.08, small-scale Gaussian noise with a CDM-like slope, isolated (non-periodic) boundaries, grid shrinking with the collapsing patch (3-4 nested levels). 1M DM + 1M baryon particles is already ~250x the particle count of the 1990s runs that produced discs.
- Present it honestly as "one proto-galactic patch with its spin given by the (unsimulated) surroundings". Optionally replace the imposed rotation by an imposed external tidal shear acting on a deliberately elliptical patch, which answers Steinmetz & Müller's objection (i)-(ii) and lets spin arise by torque.

**Which is best?** For the stated goal (viewer must see uniform -> web -> galaxy -> arms, minimal cheating) A is the best cost/realism point and is the smallest change from the user's existing 2D PM code (add nested grids, multi-mass particles, peak-centring, a thin-sheet kernel for baryons). B is the upgrade path when native or a strong GPU is available. C is the safety net and a good A/B test bed for the disc physics because it removes the cosmology.

### Gaps
- Katz & Gunn (1991) / Katz (1992) original particle numbers and softenings were not read directly (ADS redirect not followed); the description above is via Steinmetz & Müller.
- Roškar et al. (2008) cooling-halo ICs were not retrieved (search returned an unrelated paper).
- None of the three architectures has been prototyped; nested-grid boundary handling and the mixed 2D/sheet kernel are the main technical risks. GPU step-rate figures are order-of-magnitude guesses.
- The dissipation/cooling/star-formation model needed for disc formation was not researched here (assumed covered by another researcher).

---

## 8. Tricks real-time demos use to appear to span huge scale ranges

### Takeaway
Existing browser galaxy demos are small (tens of thousands of bodies with direct summation, or 2D PM toys) and reach "galaxy-like" visuals through explicit hacks rather than resolution; none found does cosmology-to-disc. The legitimate presentation tricks (logarithmic zoom camera tied to the collapsing patch, level-of-detail rendering matched to nested particle masses, variable time-lapse with an honest clock) are compatible with a physically continuous run.

### Cited Findings
- A UC Berkeley CS184 WebGL project (~21,000-25,000 bodies) uses direct pairwise gravity refreshed only every 60 time steps, a damping force to flatten particles into a disc, a hand-set rotation curve around a central black hole, and a gravitational constant that is slowly increased to speed up collapse; the authors call these "hacks" favouring appearance over accuracy — [Campbell, Ghai & Parikh 2019](https://aparikh98.github.io/CosmologicalSimulation)
- A 2D WebGPU PM notebook implements FFT Poisson, CIC deposit/interpolation and leapfrog entirely in compute shaders, periodic, from uniform-random ICs; it states PM is efficient "even for millions of particles" but publishes no grid size, particle count or frame rate — [Reusser](https://rreusser.github.io/notebooks/particle-mesh-gravity)
- A WebGL library with a PM/FFT mode reports 200,000+ particles at 10-30 fps (via search summary; not independently verified) — [three-g package listing](https://socket.dev/npm/package/three-g)
- Search summary: browser galaxy simulations typically stop at tens of thousands of particles for direct summation (one educational page claims 65K-262K with WebGPU brute force); my search (December 2026) found no real-time, million-particle, cosmological PM browser simulation; the closest hit was the 2D notebook above — [Reusser](https://rreusser.github.io/notebooks/particle-mesh-gravity)

### Inferences
- A nested-grid zoom makes several "tricks" physically legitimate rather than cosmetic (my suggestions):
  - Camera that zooms logarithmically with the collapse: frame the full 8 Mpc box at the start and end on the ~60 kpc finest grid, a x130 zoom. In comoving coordinates the web is static-looking while the camera glides in; the viewer perceives continuous scale traversal.
  - Level-of-detail rendering: coarse-tier particles drawn as large, faint, blurred splats; fine-tier as sharp points; brightness normalised by mass so tiers blend without visible seams.
  - Variable time-lapse: tens of Myr per frame before collapse, ~0.5 Myr per frame in the disc phase, with an on-screen redshift/time readout so the acceleration is disclosed.
  - Render baryons and dark matter in different palettes with density-to-brightness tone mapping (log or asinh) so both the faint web and the bright disc are visible in one frame; additive blending with HDR/bloom.
  - Seed curation: pre-screen random seeds offline (or with the coarse pathfinder pass) for a quiet late merger history and moderate spin, then expose only "good" seeds. This is selection, not falsification, and mirrors how zoom suites choose haloes (Oñorbe: selection on Lagrange volume does not bias halo properties).
- Tricks that cross the "cheating" line and should be avoided or disclosed: imposed flattening/damping forces, time-varying G, hand-set rotation curves, cross-fading to a pre-computed or hand-built disc, pre-recorded stages.

### Gaps
- No engineering write-ups were found of commercial/planetarium real-time cosmic-zoom visualisations that run live gravity (most are pre-rendered or procedural); claims about their techniques would be speculation.
- No measured WebGPU performance data for PM at 512^2-1024^2 with 1-4M particles was found; the user's own code (512^2, ~1M particles) is the best available benchmark.
