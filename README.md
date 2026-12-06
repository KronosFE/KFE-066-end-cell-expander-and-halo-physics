# KFE-066: End-Cell, Expander, and Halo Physics in a D–³He Tandem-Mirror Burner: The Mirror Ends That Set the Loss Budget

- **Paper:** [10.5281/zenodo.24546878](https://doi.org/10.5281/zenodo.24546878)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The ends of a tandem mirror set its loss budget: the depth of the confining potential, the stability of the plug, and the way the unavoidable end-loss stream is spread and recovered determine whether the whole machine confines. We assemble the end-cell, expander and halo physics of the Kronos deuterium-helium-3 (D-3He) tandem-mirror burner at its frozen operating point (engineering gain Q_E 1.318, neutron fraction 5.44 percent, plug-coil peak on-conductor field 26.49 T, central-cell field 5.50 T, direct-conversion efficiency 0.70 (design basis; 0.49 floor)) into one quantified loss budget. The ends are first cast as a formal problem: the ambipolar potential, the Pastukhov-Cohen electrostatic-confinement time, the thermal-barrier plugging relation, the sloshing-ion off-midplane well, the interchange energy principle with a hot stabilizer, the diamagnetic mirror ratio R_mc = R_vac / sqrt(1 - beta_c), and flux-tube expansion. A sloshing-ion population injected at 50 degrees places the confining-potential peaks off the midplane at z/L_m about 0.24 with a well depth delta_phi about +0.38 T_i; an energetic near-isotropic 90 keV kinetic stabilizer quenches the residual driven mode monotonically, the normalized growth rate falling 0.037, 0.024, 0.011, suppressed as the stabilizer fraction rises 0, 0.15, 0.30, 0.45, collapsing the saturated amplitude from 145 times to 3 times, so f_s above 0.30 stabilizes; and an electron-cyclotron thermal barrier that holds the central electrons near 90 keV is worth a factor 2.8 in engineering gain (Q_E 0.47 -\> 1.318). The mirror-ratio optimum sits at a design knee R_mc about 4.6 (throat field 17 T), reached because the central cell is diamagnetically deepened from a vacuum ratio 3.09 at beta_c 0.55. The expander delivers the about 1450-times throat-area flux expansion needed to bring the end-wall heat flux to its 2.5 MW per square metre limit; at that working flux the expander region carries about 816 MW, and a dedicated halo scraper intercepts the scrape-off layer outside the core flux tube. Against WHAM, the gas-dynamic trap, TMX-U thermal-barrier identification, and the classical venetian-blind direct converter, each figure is competitive and conservative. The honest gate is stated plainly: the 90 keV ion temperature and the D-3He burn are extrapolations beyond WHAM's present regime, to be confirmed at commissioning, and no achieved Q_E above 1.318 is claimed. The heavy kinetic and field solves ran on a GPU high-performance-computing campaign. Function-first naming: the burner (Aegis and MetroVolt) and the breeder (Hyperion) are named by what they do, and neither is presented as a net-power plant; economics is reported separately. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`end-cell-expander-and-halo-physics-in-a-d-3he-tandem-mirror.pdf`](end-cell-expander-and-halo-physics-in-a-d-3he-tandem-mirror.pdf) | The paper, print-clean PDF |
| [`end-cell-expander-and-halo-physics-in-a-d-3he-tandem-mirror.html`](end-cell-expander-and-halo-physics-in-a-d-3he-tandem-mirror.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-066%20%E2%80%94%20end-cell-expander-and-halo-physics-in-a-d-3he-tandem-mi/end-cell-expander-and-halo-physics-in-a-d-3he-tandem-mirror.html)) |
| [`KFE-066_package/`](KFE-066_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-066_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-066_LICENSE-DATA`](KFE-066_package/KFE-066_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-066_package
sh KFE-066_verify.sh       # check every file against its SHA-256 checksum
sh KFE-066_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-066_REPRODUCE.md`](KFE-066_package/KFE-066_REPRODUCE.md).
Provenance and validation: [`KFE-066_PROVENANCE.md`](KFE-066_package/KFE-066_PROVENANCE.md).
Field definitions: [`KFE-066_DATA_DICTIONARY.md`](KFE-066_package/KFE-066_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *End-Cell, Expander, and Halo Physics in a D–³He Tandem-Mirror Burner: The Mirror Ends That Set the Loss Budget*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546878

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
