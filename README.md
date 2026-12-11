# Kerala oral cancer screening — cost-utility reanalysis

A decision-analytic Markov cohort reanalysis of the Kerala oral cancer visual-screening randomized trial, testing whether the QALY case for screening in high-risk populations survives correction of four structural methodological assumptions common in prior cost-utility literature.

**Primary result (v0.6 base case):** Incremental QALYs = −0.017 per person (screening dominated); incremental cost ₹13,381 (~USD 161) per person. All fourteen pre-specified scenarios yield negative ΔQALY. Screening is not cost-effective under any conventional willingness-to-pay threshold.

**Under additional structural extensions:**
- v0.7 psychological adjustment: ΔQALY = −0.047
- v0.7 + explicit OPMD surgery (Scenario S+): ΔQALY = −0.071

**Primary policy conclusion:** Kerala's mortality reduction remains the defensible justification for screening; QALY-based reports of screening as dominant reflect fragile methodological assumptions.

---

## Repository structure

```
.
├── src/                 Python model code
│   ├── kerala_cua_model.py    Core Markov model (v0.6/v0.7, SRS life table)
│   ├── psa_and_figures.py     PSA, DSA, figure generation
│   ├── run_v07.py             v0.7 psychological + Scenario S+ extensions
│   ├── apply_srs_life_table.py  SRS 2018-22 life table integration
│   ├── diagnostic_opmd.py     OPMD dynamics diagnostic
│   ├── make_fig2_clean.py     Model structure figure
│   └── *.R                    Earlier R heemod skeletons (superseded)
├── manuscript/          Submission-ready documents
│   ├── MANUSCRIPT_LANCET_ready.{md,docx}  Lancet-formatted manuscript
│   ├── MANUSCRIPT_v1_4_FINAL.{md,docx}    Extended consolidated version
│   ├── TABLE_S3_CHEERS_2022.{md,docx}     CHEERS reporting checklist
│   └── analysis_plan_and_reporting_framework.md
├── parameters/          Parameter tables with sources
├── results/
│   ├── v06/             Primary base case results
│   ├── v07/             Psychological extension results
│   └── diagnostics/     OPMD dynamics diagnostic
└── archive/             Prior manuscript versions (provenance)
```

---

## How to reproduce

**Requirements:** Python 3.11+, NumPy, pandas, matplotlib. See `requirements.txt`.

```bash
pip install -r requirements.txt

# Primary base case + all 14 scenarios
python src/kerala_cua_model.py

# PSA (5,000 iterations) + DSA + figures
python src/psa_and_figures.py

# v0.7 psychological + Scenario S+ extensions
python src/run_v07.py

# OPMD dynamics diagnostic (figure + summary)
python src/diagnostic_opmd.py

# Model structure figure (Figure 2)
python src/make_fig2_clean.py
```

All parameter values are Python dataclass defaults in `src/kerala_cua_model.py`. Modify the `Params` dataclass to test alternative assumptions.

---

## Key parameter choices (v0.6 base case)

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `u_well` | 0.85 | Indian age-adjusted norm at age 49 (Jyani 2022) |
| `u_opmd_und` | 0.85 | Asymptomatic, unaware — equal to Well |
| `u_opmd_mng` | 0.83 | Small chronic burden for surveillance + cancer label |
| `baseline_opmd_prev` | 0.05 | Derived from Kerala first-round screening yield |
| `p_opmd_mng_ca_mult` | 1.0 | Surveillance does not reduce progression (sensitivity: 0.5) |
| `p_opmd_ca` | 0.01/y | Base; sensitivity 0.005, 0.02, Kerala-observed 0.0026 |
| `p_opmd_reg` | 0.05/y | Silverman 1984 annualized from 7-year cumulative |
| Background mortality | SRS 2018-22 | India Sample Registration System abridged life table |

---

## Four structural corrections tested

The paper's central argument is that four assumptions common in prior cost-utility literature on oral cancer screening are methodologically fragile. Correcting each individually and in combination:

| Correction | Individual Δ on ΔQALY |
|------------|------------------------|
| Utility coherence (precancer ≤ Well) | ≈ −0.056 |
| No implicit therapeutic benefit of surveillance | ≈ −0.006 |
| Empirically-derived baseline OPMD prevalence (5%) | ≈ −0.008 |
| Psychological adjustment of survivorship utilities | ≈ −0.030 |
| **Combined** | **≈ −0.100 (from +0.04 to −0.06)** |

---

## Citation

If you use this code or model, please cite:

> Cirillo N. The QALY case for oral cancer visual screening depends on four fragile methodological assumptions: a cost-utility reanalysis of the Kerala randomized trial. [Submitted to *The Lancet Regional Health – Southeast Asia*, 2026].

Code: Zenodo DOI will be issued at publication via GitHub-Zenodo integration.

---

## Data sources

All parameters derived from peer-reviewed literature — no proprietary data. Primary sources:

- Sankaranarayanan R et al. *Lancet* 2005; 365:1927–33 (Kerala 9-year results)
- Sankaranarayanan R et al. *Oral Oncol* 2013; 49:314–21 (Kerala 15-year results)
- Thankappan K et al. *Value Health Reg Issues* 2026; 54:101576 (Indian EQ-5D utilities)
- Liu R et al. *Oral Oncol* 2026; 181:108097 (HN cancer utility meta-analysis)
- Chauhan AS et al. *PLoS One* 2018; 13:e0191132 (Indian cost data)
- Dwivedi P et al. *Lancet Reg Health SEA* 2023; 16:100224 (prior CUA, benchmarked against)
- Office of the Registrar General India. SRS Abridged Life Tables 2018-2022.

Full reference list in `manuscript/MANUSCRIPT_LANCET_ready.md`.

---

## License

MIT License — see `LICENSE` file.
