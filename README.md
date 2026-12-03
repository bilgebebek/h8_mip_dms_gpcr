# Testing the H8 membrane insertion propensity (MIP) principle with GPCR deep mutational scans

## Question
Do helix 8 (H8) mutations that change membrane insertion propensity (ΔMIP) also change receptor surface expression or trafficking in deep mutational scanning (DMS) data?

## Background
Schmidt et al. (2025) showed that the membrane insertion propensity (MIP) of GPCR H8 predicts constitutive internalization of the receptor. MIP does not correlate with agonist-induced internalization, β-arrestin recruitment or G protein coupling. The paper did not test single-residue mutations across whole receptors. DMS data provide thousands of such mutations, so they allow an independent test.

## MIP definition
MIP = ⟨µH⟩ × P(α-H)

- ⟨µH⟩: hydrophobic moment of the H8 sequence (HeliQuest).
- P(α-H): predicted α-helical propensity (NetSurfP).
- ΔMIP = MIP(mutant) − MIP(wild type).

Source: Fig. S4B of Schmidt et al. (2025). How per-residue NetSurfP output is reduced to one P(α-H) value is not stated there. This is an open assumption, tested by reproducing the paper's values for β2 and AT1.

## Approach
1. Build a coverage table of receptors, assays, scan types, H8 positions and H8 variants.
2. Compute ΔMIP for each H8 mutation.
3. Compare ΔMIP with standardised DMS scores, separating expression-based assays from signaling assays.
4. Test simple ML models with leave-one-receptor-out validation.
5. Run short molecular dynamics (MD) on 2–3 systems.

## Receptors
µOR, β2AR, CCR5, CXCR4, AT1R. Negative control: MC4R (melanocortin receptors show no membrane binding in the paper). GPR161 is optional. Final selection depends on coverage in the database.

## Expected outcomes
- ΔMIP correlates with DMS scores in expression-based assays. This is not tested in Schmidt et al. (2025). That paper reports no correlation between MIP and agonist-induced internalization, β-arrestin recruitment or G protein coupling, so we expect weaker or no correlation in signaling assays and in the MC4R control.
- A model using ΔMIP predicts DMS effects better than simple baselines such as hydrophobicity or net charge, and holds up under leave-one-receptor-out validation. If it doesn't, ΔMIP adds little beyond simple properties.
- In short MD simulations of 2–3 systems, mutants with lower MIP show weaker H8 association with the bilayer than wild type, and the reverse for higher MIP. These simulations are illustrative only.

## Data
- Database: GPCR-DMS Database v1.1.0 (Howard, M. K.), per-variant data from 21 published GPCR studies in 24 datasets across 14 human receptors, aligned to GPCRdb numbering. Zenodo: [10.5281/zenodo.24387304](https://doi.org/10.5281/zenodo.24387304). Code: [GitHub](https://github.com/matthewkarlhoward/GPCR-DMS-Database).
- The download is a ~214 MB zip. Raw data are not committed to this repository. Run `scripts/download_data.py` to fetch them into `data/`.
- Licensing: each dataset keeps its own license. The MIT license covers only the compilation. Four datasets are non-commercial (RHO_Chen2026, CNR2_MoralesPastor2025, AGTR1_Boora2026, PTGFR_Boora2026), and AGTR1_Cao2023 states no reuse license. Check each license before sharing results.
- Each dataset used is cited from the database's `REFERENCES.md`.

## Repository structure

```text
.
├── data/          # Raw data, not committed; filled by scripts/download_data.py
├── scripts/       # Data download and processing scripts
├── src/           # mip.py and analysis code (planned)
├── results/       # Tables and figures (planned)
└── README.md
```

- `data/` is created when you run `python scripts/download_data.py` (~214 MB download).
- `src/` will hold the MIP calculation (`mip.py`) and the analysis code.
- `results/` will hold the output tables and figures.


## Limitations
- ΔMIP is a sequence-based estimate and does not model the membrane directly.
- DMS assays differ between studies, so scores are standardised within each study.
- The DMS data may cover few H8 positions per receptor.

## References
- Schmidt JH, Herlo R, Rombach J, et al., Madsen KL. Membrane curvature association of amphipathic helix 8 drives constitutive endocytosis of GPCRs. *Science Advances* 11(33), 2025. DOI: [10.1126/sciadv.adv1499](https://doi.org/10.1126/sciadv.adv1499)
- Howard MK. GPCR-DMS Database v1.1.0. Zenodo, 2026. DOI: [10.5281/zenodo.24387304](https://doi.org/10.5281/zenodo.24387304)
- Pándy-Szekeres G, Munk C, Tsonkov TM, Mordalski S, Harpsøe K, Hauser AS, Bojarski AJ, Gloriam DE. GPCRdb in 2018: adding GPCR structure models and ligands. *Nucleic Acids Research*, 2017 (published online Nov 16). DOI: [10.1093/nar/gkx1109](https://doi.org/10.1093/nar/gkx1109)
- Original study for each dataset used (see `REFERENCES.md` in the database).

# h8_mip_dms_gpcr
