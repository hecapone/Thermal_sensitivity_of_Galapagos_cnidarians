# Model location and specification table (MLast)

Companion to README.md and DATA_DICTIONARY.md. Chunk names refer to the final R Markdown file supplied in the documentation ZIP. The primary input is `Output/Photo.R_full.csv`; oxygen analyses additionally use `Output/Oxygen_saturation_QC.csv` and incubation metadata. This is a source-code documentation audit, not a new model fit.

| Analysis | Response and predictors / specification | Scope and inference | Rmd chunk(s) | Manuscript output |
|---|---|---|---|---|
| Species Q10 | (mean R32 / mean R20)^(10/12), arithmetic untransformed means | Four species; descriptive endpoint sensitivity | `q10-species` | Table 1, Fig. 2 |
| Individual Q10 | (R32 / R20)^(10/12) | Complete endpoints only; 35 individuals | `q10-individual` | Table S1 |
| Arrhenius activation energy | lm(ln_rate ~ inv_kT); inv_kT = 1/[k_B × (Temp.C + 273.15)]; E = negative slope | Separate regression per individual; nominal 20, 24, 28, 30, 32°C; measured temperature predictor; 36 individuals | `arrhenius-regressions`, `arrhenius-summary` | Tables 1, S1; Figs. 1, 2, S1 |
| Activation energy differences | One-way ANOVA E ~ Species | Individual E; four species | `arrhenius-anova` | Table 2 |
| Pairwise activation energy | Equal-variance pairwise t-tests; Bonferroni adjustment | Six species contrasts | `arrhenius-pairwise` | Table S3, Fig. 2 |
| Respiration differences | aov(log_rate ~ Species) | Separate tests at 20, 24, 28, 30, 32, 34, 36°C; Holm adjustment across seven tests | `rate-anovas`, `assumption-tests` | Table 2 |
| Habitat comparisons | Welch two-sample t-tests on log respiration, octocorals vs shallow species | Seven shared temperatures; Holm adjustment; descriptive percentage differences from raw means | `habitat-comparisons` | Table S2 |
| Environmental temperature | Descriptive site means and date ranges | Cerro Mundo and Cerro Tijeretas, 2023 | `temperature-comparison` | Study context |
| Thermal response shape | Five nonlinear candidates; AICc = AIC + 2k(k+1)/(n-k-1), k includes residual variance | Individual profiles, full available temperatures; undefined AICc set to Inf | `model-definitions`, `fit-all-models`, `model-selection-results` | Table S4 |
| Exploratory thermal optima | Gaussian fitted optimum parameter | Exploratory, not primary model-selection conclusion | `gaussian-optima-check` | Supporting interpretation |
| Oxygen reconstruction | Equilibrium oxygen solubility and density from gsw; pressure and water-vapor correction; observed concentration divided by equilibrium concentration ×100 | Optional reconstruction; 260 biological recordings; metadata windows | `oxygen-inventory`, `oxygen-unit-reader`, `oxygen-unit-checks`, `oxygen-metadata`, `oxygen-window-check`, `oxygen-solubility`, `oxygen-trial-summary` | Oxygen QC outputs |
| Duration and depletion | Metadata duration; 100 × (initial concentration − final concentration)/initial concentration | 260 trials; descriptive benchmarks | `incubation-duration-and-depletion`, `oxygen-summary`, `oxygen-thresholds` | Supporting oxygen QC |
| Initial oxygen association | Null: log_resp ~ treatment + (1 \| individual); full: log_resp ~ treatment + Species:sat_start_centered10 + (1 \| individual) | 179 observations, 20–32°C; maximum likelihood; nested likelihood-ratio test; species-specific Wald intervals | `oxygen-centering`, `oxygen-primary-model`, `oxygen-primary-effects` | Table S5 |
| Full-range oxygen sensitivity analysis | Same null and full formulas | 260 observations; maximum likelihood; nested likelihood-ratio test | `oxygen-full-model` | Table S5 |

## Thermal response candidate formulas

The following are the formulas implemented in `model-definitions`. T is absolute temperature (K), Tref = 293.15 K, and k_B = 8.617 × 10^-5 eV/K. Gaussian and sigmoid temperature arguments are in °C.

- Exponential: r0 × exp[(e/k_B)(1/Tref − 1/T)].
- Gaussian: rmax × exp[−0.5((temp − topt)/a)^2].
- Boltzmann sigmoid: a + (b−a)/(1 + exp[−(temp−tm)/s]).
- Pawar: r_tref × exp[(e/k_B)(1/Tref−1/T)] × D(Tref)/D(T), where D(T)=1+(e/(eh−e))exp[(eh/k_B)(1/Topt−1/T)].
- High-temperature Sharpe–Schoolfield: r_tref × exp[(e/k_B)(1/Tref−1/T)] × D(Tref)/D(T), where D(T)=1+exp[(eh/k_B)(1/Th−1/T)].

The fitted candidates are compared within each individual, not across species. See the Rmd for parameter bounds, starting values and fitting implementation.

## Oxygen model interpretation

`treatment` is the interaction of species and nominal temperature; `individual` is the interaction of species and biological individual ID. `sat_start_centered10` is initial oxygen saturation minus its species-temperature mean, divided by ten. The species-specific slope beta is converted to percent respiration change as 100 × (exp(beta) − 1); the Wald interval uses beta ± 1.96 SE before transformation. These are observational associations, not causal estimates. The centered diagnostic figure shows descriptive linear fits, not mixed-model predictions.

## Output locations

- `write-primary-tables`: primary and supplementary thermal tables.
- `fig1`, `fig2`, `figS1`: manuscript figure exports.
- `oxygen-export`, `oxygen-model-export`, `oxygen-additional-exports`: oxygen tables, model objects and diagnostics.
- `oxygen-diagnostic-figures`: supporting diagnostic plots.
- `session-info`: computational environment.

The historical respiration extraction and normalization chunks are disabled by default and were not independently rerun during this documentation audit. The default workflow uses the supplied processed data. The optional oxygen reconstruction is separate from historical respiration estimation.
