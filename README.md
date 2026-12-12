# Steep thermal sensitivity coexists with sustained respiration under acute warming in Galápagos octocorals

This repository contains the experimental data, R analysis code, statistical outputs, and figures associated with the manuscript *Steep thermal sensitivity coexists with sustained respiration under acute warming in Galápagos octocorals*.

**Authors:** Haley E. Capone (corresponding author), Isabel Silva, Margarita Brandt, John F. Bruno

**Journal:** Marine Ecology Progress Series

**Manuscript DOI:** To be added upon publication.

**Corresponding author:** Haley E. Capone (hecapone@gmail.com)

## Quick start

Download or clone the repository, retain its directory structure, and open the R Markdown document in RStudio. Install the default analysis dependencies listed under [Software requirements](#software-requirements), then select **Knit to HTML** with the document directory as the knitting directory.

The default workflow uses the supplied processed respiration and oxygen saturation data; raw oxygen reconstruction is optional. See [Reproducing the analyses](#reproducing-the-analyses) for detailed instructions.

## Documentation

- [Data dictionary](DATA_DICTIONARY.md): column definitions, units, dataset dimensions, missing values, and data provenance.
- [Model specifications](MODEL_SPECIFICATIONS.md): response variables, predictors, statistical methods, R Markdown chunk locations, and corresponding manuscript results.
- [Computational environment](sessionInfo.txt): recorded R and package versions.

## Abstract

Understanding how temperature governs metabolism is increasingly urgent under anthropogenic warming, particularly for sessile ectotherms unable to track shifting thermal environments. In marine systems, respiratory responses to temperature remain poorly resolved, with limited comparisons among species occupying distinct thermal habitats. We quantified dark respiration across 20–36°C in four Galápagos ahermatypic cnidarians: two deeper-dwelling octocorals (*Pacifigorgia darwinii* and *Muricea plantaginea*), the shallow-dwelling cup coral *Tubastraea coccinea*, and the sea anemone *Bunodosoma grande*. Cool-water octocorals exhibited higher respiration rates than shallow-water species across most experimental temperatures, despite occupying cooler habitats, contrary to the respiration-based prediction derived from the ‘hotter-is-better’ hypothesis. Temperature sensitivity coefficients (Q<sub>10</sub>), calculated over 20–32°C, were higher in octocorals (2.23–2.56) than in shallow species (1.44–1.62), consistent with predictions of the climatic variability hypothesis for organisms from comparatively stable thermal environments. Replicate-level Arrhenius activation energies showed the same pattern, with no significant difference between the two shallow-water species. Although model selection favored monotonically increasing responses for all replicates, respiration declined at higher temperatures in some individuals, with greater relative support for Gaussian models in *P. darwinii* suggesting thermal optima near 33°C. These results suggest habitat-linked thermal specialization, with cool-water octocorals exhibiting unexpectedly high respiration rates alongside steep thermal sensitivity. Upwelling-associated food availability may help meet the energetic demands associated with elevated respiration, while rapidly increasing oxygen consumption during acute warming raises questions about the sustainability of these responses under prolonged warming.

**Keywords:** thermal sensitivity, Q10, activation energy, octocorals, upwelling, Galápagos, climatic variability hypothesis, ahermatypic cnidarians

## Study species

| Species | Species code | Taxonomic group | Habitat grouping |
|---|---|---|---|
| *Pacifigorgia darwinii* | `Pdarw` | Octocoral | Deeper-dwelling |
| *Muricea plantaginea* | `Mplan` | Octocoral | Deeper-dwelling |
| *Bunodosoma grande* | `Bgran` | Sea anemone | Shallow-dwelling |
| *Tubastraea coccinea* | `Tcocc` | Scleractinian cup coral | Shallow-dwelling |

The analytical dataset contains 260 respiration measurements from 36 independent biological replicates (nine individuals per species). Individuals were measured repeatedly across experimental temperature treatments.

## Repository structure

The following tree shows the principal files and directories (individual recordings and supporting outputs are abbreviated).

```text
Thermal_sensitivity_of_Galapagos_cnidarians/
├── README.md
├── DATA_DICTIONARY.md
├── MODEL_SPECIFICATIONS.md
├── CITATION.cff
├── LICENSE
├── LICENSE-CODE
├── LICENSE-DATA
├── sessionInfo.txt
├── Capone_etal_thermal_sensitivity_Galapagos_cnidarians.Rmd
├── Capone_etal_thermal_sensitivity_Galapagos_cnidarians.html
├── Cnidarians_metadata.csv
├── temperature_logger_2023.csv
├── AFDW_vols.csv
├── Dark_resp_files/
├── Output/
│   ├── Photo.R_full.csv
│   ├── Oxygen_saturation_QC.csv
│   └── statistical tables and supporting outputs
└── Figures/
    ├── Fig1_thermal_arrhenius.pdf
    ├── Fig2_temperature_sensitivity.pdf
    ├── Fig_S1_individual_profiles.pdf
    └── Oxygen_diagnostics/
```

| File or directory | Description |
|---|---|
| `Capone_etal_thermal_sensitivity_Galapagos_cnidarians.Rmd` | Consolidated R Markdown document containing data processing, statistical analyses, oxygen quality control, and figure and table generation. |
| `Capone_etal_thermal_sensitivity_Galapagos_cnidarians.html` | Rendered analytical report containing code, results, and figures. |
| `Cnidarians_metadata.csv` | Experimental incubation metadata, including specimen identifiers, temperature treatments, incubation times, chamber volumes, ash-free dry weights, and blank identifiers. |
| `temperature_logger_2023.csv` | In situ temperature logger observations from 2023. |
| `Dark_resp_files/` | Species-organized PreSens recordings used for optional oxygen reconstruction, and original rate-estimation PDFs. |
| `AFDW_vols.csv` | Original specimen mass and volume measurements documenting AFDW derivation. |
| `Output/` | Processed respiration data, oxygen quality-control datasets, statistical tables, and supporting analytical outputs. |
| `Figures/` | R-generated manuscript and supplementary figures. |
| `Figures/Oxygen_diagnostics/` | Supporting oxygen quality-control and statistical diagnostic figures. |
| `sessionInfo.txt` | R version, package versions, and computational environment information. |
| `DATA_DICTIONARY.md` | Variable definitions, units, species codes, and dataset documentation. |
| `MODEL_SPECIFICATIONS.md` | Model location and specification table linking analyses, data, code, and manuscript results. |
| `CITATION.cff` | Repository citation metadata. |

## Data description

### Principal analytical inputs

| File | Dimensions (rows × columns) | Role |
|---|---:|---|
| `Cnidarians_metadata.csv` | 289 × 13 | Incubation metadata |
| `AFDW_vols.csv` | 40 × 7 | Supporting specimen-level biomass measurements |
| `temperature_logger_2023.csv` | 5,616 × 5 | Environmental temperature observations |
| `Output/Photo.R_full.csv` | 260 × 25 | Reference processed respiration dataset |
| `Output/Oxygen_saturation_QC.csv` | 260 rows | Reference incubation-level oxygen summary |
| `Dark_resp_files/` | 289 recording files | Optional oxygen reconstruction |

The two reference datasets in `Output/` are inputs to the default workflow despite their directory location. The remaining statistical tables and diagnostic outputs are generated by the analysis. Detailed variable documentation, including shared recording-file formats, is provided in the [data dictionary](DATA_DICTIONARY.md).

### Experimental metadata

`Cnidarians_metadata.csv` contains incubation-level metadata for biological and blank chamber recordings. These metadata are used to associate oxygen recordings with experimental treatments, biological replicates, incubation windows, chamber volumes, and ash-free dry weights (AFDW).

The supporting `AFDW_vols.csv` records specimen-level mass and volume measurements. AFDW equals `Pre.Dry.Burn` minus `Post.Burn` (g), as verified against all 40 rows. The final incubation-specific chamber volumes and AFDW values used in the analysis are supplied in `Cnidarians_metadata.csv`; the specimen volume field is not the chamber volume.

### Processed respiration data

`Output/Photo.R_full.csv` contains the processed, blank-corrected, mass-normalized respiration measurements used in the manuscript analyses.

Respiration rates are expressed as µmol O₂ g AFDW⁻¹ h⁻¹.

**Note on historical variable names:** The column `umol.cm2.hr` retains its original name from the historical processing workflow but represents mass-normalized respiration, not area-normalized respiration.

### Environmental temperature data

`temperature_logger_2023.csv` contains temperature observations from Cerro Mundo and Cerro Tijeretas used to characterize environmental thermal conditions.

### Oxygen recordings

`Dark_resp_files/` contains 289 PreSens oxygen recording files, comprising 260 biological incubations and 29 blank recordings.

These files contain time-series measurements of dissolved oxygen concentration, temperature, salinity, atmospheric pressure, and associated instrument metadata.

The oxygen saturation reconstruction uses the biological recordings and corresponding incubation metadata.

The same species-organized directory also preserves 289 original rate-estimation PDFs. No duplicate raw-data directory is required.

See `DATA_DICTIONARY.md` for additional information on variable definitions and measurement units.

## Reproducing the analyses

The consolidated R Markdown document contains three analytical workflows:

1. Reproduction of the manuscript analyses using the supplied processed respiration and oxygen saturation datasets.
2. Optional reconstruction of oxygen saturation and associated quality-control summaries from the PreSens recordings.
3. Historical respiration-rate processing using the original LoLinR workflow.

### Software requirements

The analyses were conducted using R version 4.2.2.

The principal R packages used in the analysis are:

| Package | Version | Purpose |
|---|---|---|
| `tidyverse` | 2.0.0 | Data manipulation and analysis |
| `ggplot2` | 3.4.3 | Data visualization |
| `cowplot` | 1.1.3 | Figure assembly |
| `ggtext` | 0.2.0 | Figure text formatting |
| `minpack.lm` | 1.2-3 | Nonlinear model fitting |
| `car` | 3.1-1 | Statistical diagnostics |
| `lme4` | 1.1-31 | Linear mixed-effects models |
| `gsw` | 1.1-1 | Oxygen solubility and seawater density calculations |
| `LoLinR` | 0.0.0.9000 | Historical respiration-rate estimation |
| `rmarkdown` | 2.20 | Analytical report generation |
| `knitr` | 1.42 | R Markdown execution |

The complete computational environment is documented in [`sessionInfo.txt`](sessionInfo.txt). `gsw` is required only for optional oxygen reconstruction; `LoLinR` is required only for historical respiration-rate processing. Neither is required for the default manuscript workflow.

To install the principal packages required for the default analysis:

```r
install.packages(c(
  "tidyverse",
  "ggplot2",
  "cowplot",
  "ggtext",
  "minpack.lm",
  "car",
  "lme4",
  "rmarkdown",
  "knitr"
))
```

These commands install currently available package versions. The versions documented in `sessionInfo.txt` correspond to the original analysis environment.

### Workflow 1: Reproduce the manuscript analyses (default)

1. Clone or download this repository.
2. Open `Capone_etal_thermal_sensitivity_Galapagos_cnidarians.Rmd` in RStudio.
3. Ensure the R Markdown document is located in the repository root and that the original folder structure is retained.
4. Confirm that the following input files are available:

   - `Cnidarians_metadata.csv`
   - `temperature_logger_2023.csv`
   - `Output/Photo.R_full.csv`
   - `Output/Oxygen_saturation_QC.csv`

5. Retain the default YAML parameters:

```yaml
params:
  reconstruct_oxygen: false
  raw_dir: "Dark_resp_files"
```

6. Select **Knit to HTML** in RStudio, using the document directory as the knitting directory.

Alternatively, the report can be generated from R while working in the repository root:

```r
rmarkdown::render(
  "Capone_etal_thermal_sensitivity_Galapagos_cnidarians.Rmd",
  params = list(
    reconstruct_oxygen = FALSE,
    raw_dir = "Dark_resp_files"
  )
)
```

The default workflow uses the supplied processed respiration and oxygen saturation datasets and regenerates the manuscript statistical analyses, figures, tables, and supporting oxygen diagnostic outputs.

This workflow was successfully rendered in a fresh R session before the final repository reorganization. The reorganized repository should be tested in a fresh session using the instructions above.

### Workflow 2: Reconstruct oxygen saturation from recordings

The optional oxygen reconstruction workflow recalculates oxygen saturation from the PreSens recordings and experimental incubation metadata.

Install the additional package:

```r
install.packages("gsw")
```

Set the R Markdown parameters to:

```yaml
params:
  reconstruct_oxygen: true
  raw_dir: "Dark_resp_files"
```

Knit the document using the repository root as the knitting directory.

The reconstruction workflow includes:

- Inventory and validation of oxygen recording files.
- Verification of measurement units and instrument metadata.
- Matching biological recordings to experimental incubation metadata.
- Extraction of the recorded observations within experimental incubation windows.
- Calculation of oxygen solubility and saturation using temperature, salinity, seawater density, and atmospheric pressure.
- Calculation of initial, minimum, mean, and final oxygen saturation.
- Calculation of relative oxygen depletion during incubations.
- Generation of incubation-level quality-control datasets and summary statistics.

The reconstructed oxygen saturation dataset is saved to `Output/Oxygen_saturation_QC.csv`.

Oxygen saturation and relative oxygen depletion are distinct quantities. Saturation describes oxygen concentration relative to equilibrium solubility under the recorded environmental conditions, whereas relative depletion describes the proportional reduction in oxygen concentration during an incubation.

The oxygen saturation and depletion benchmarks used in the diagnostic analyses are descriptive quality-control benchmarks and should not be interpreted as experimentally established physiological thresholds for the study species.

### Workflow 3: Historical respiration-rate processing

The R Markdown document also preserves the historical workflow used to estimate respiration rates from oxygen concentration time series, including linear-region selection using LoLinR, blank correction, chamber-volume conversion, and normalization by ash-free dry weight.

This section is disabled by default to preserve the original processed respiration dataset and avoid unintentionally overwriting the analytical inputs.

The original LoLinR version was:

- Version: `0.0.0.9000`
- GitHub repository: `colin-olito/LoLinR`
- GitHub commit: `2f30b80cfd7891690ec4d8395aa6db5baa5e7038`

The historical installation command is retained for documentation:

```r
remotes::install_github(
  "colin-olito/LoLinR",
  ref = "2f30b80cfd7891690ec4d8395aa6db5baa5e7038",
  upgrade = "never"
)
```

LoLinR is not required to reproduce the default manuscript analyses or reconstruct oxygen saturation.

The historical respiration-rate processing workflow has been retained for transparency but was not independently rerun as part of the final manuscript revision. The supplied processed respiration dataset is the reference input for reproducing the manuscript results. If investigating historical processing, work in a separate copy of the repository; the disabled code can overwrite the reference dataset. The historical intermediate `Photo.R.csv` is not required for the default workflow and is not included in the current tree.

## Analytical overview

See [MODEL_SPECIFICATIONS.md](MODEL_SPECIFICATIONS.md) for the Model Location and Specification Table (MLast), linking individual analyses to their data variables, code chunks, and manuscript methods and results.

The R Markdown document includes the following analytical components:

- Species-specific temperature sensitivity coefficients (Q10), calculated from mean respiration rates over 20–32°C.
- Individual-level Arrhenius activation energies (E), estimated over the rising portion of the experimental temperature range.
- Interspecific comparisons of respiration rates at shared experimental temperatures.
- Interspecific comparisons of activation energies, including adjusted pairwise comparisons.
- Planned comparisons between deeper-dwelling octocorals and shallow-dwelling species.
- Individual-level thermal response model fitting and AICc-based model selection.
- Exploratory Gaussian thermal optimum estimates.
- Oxygen saturation, incubation duration, and relative oxygen depletion summaries.
- Exploratory mixed-effects models evaluating associations between initial oxygen saturation and respiration within species and temperature treatments.

Thermal response model selection compares exponential, Gaussian, Boltzmann, Pawar, and high-temperature Sharpe–Schoolfield formulations. Model-derived thermal optima are treated as exploratory rather than primary measures of interspecific thermal performance.

## Manuscript figures

The following figures are generated by the R Markdown document and saved in `Figures/`.

| Manuscript figure | File | Description |
|---|---|---|
| Figure 1 | `Fig1_thermal_arrhenius.pdf` | Species-specific respiration responses and fitted Arrhenius relationships. |
| Figure 2 | `Fig2_temperature_sensitivity.pdf` | Species-level Q10 and individual-level activation energy estimates. |
| Figure S1 | `Fig_S1_individual_profiles.pdf` | Individual respiration profiles and fitted Arrhenius relationships. |

PNG and TIFF versions are also provided.

The species illustrations included in the publication version of Figure 1 were added separately during figure preparation and are not generated by the R Markdown document.

## Manuscript and supplementary tables

The following tables are exported to `Output/`.

| Manuscript table | File | Description |
|---|---|---|
| Table 1 | `Table_1.csv` | Species-level respiration rates, Q10, and activation energies. |
| Table 2 | `Table_2.csv` | Interspecific comparisons of respiration rates and activation energies. |
| Table S1 | `Table_S1_individual_E_Q10.csv` | Individual-level activation energies and Q10 estimates. |
| Table S2 | `Table_S2_habitat_comparisons.csv` | Planned comparisons between deeper- and shallow-dwelling species. |
| Table S3 | `Table_S3_pairwise_E.csv` | Pairwise interspecific comparisons of activation energies. |
| Table S4 | `Table_S4_model_selection.csv` | Individual-level thermal response model selection results. |
| Table S5 | `Table_S5_oxygen_associations.csv` | Exploratory mixed-effects model estimates of associations between initial oxygen saturation and respiration. |

Additional supporting statistical outputs include:

- `Table_E_summary.csv`
- `Table_rate_ANOVAs.csv`

## Oxygen quality control and diagnostic outputs

The repository includes additional datasets and figures documenting the oxygen quality-control analyses conducted during manuscript revision.

### Recording validation and incubation-level data

- `Oxygen_raw_inventory.csv`
- `Oxygen_window_QC.csv`
- `Oxygen_saturation_QC.csv`
- `Oxygen_relative_depletion_trials.csv`

### Summary statistics

- `Incubation_duration_summary.csv`
- `Oxygen_relative_depletion_summary.csv`
- `Oxygen_relative_depletion_by_species.csv`
- `Oxygen_saturation_overall.csv`
- `Oxygen_saturation_by_species.csv`
- `Oxygen_saturation_by_temperature.csv`
- `Oxygen_saturation_thresholds.csv`
- `Oxygen_primary_70pct_check.csv`
- `Oxygen_primary_thresholds.csv`

### Exploratory oxygen–respiration associations

- `Oxygen_respiration_20_32C.csv`
- `Oxygen_respiration_all_temperatures.csv`
- `Oxygen_respiration_joined.csv`
- `Oxygen_model_comparisons.csv`
- `Oxygen_model_diagnostics.csv`
- `Oxygen_diagnostic_models.rds`

The exploratory mixed-effects models evaluate species-specific associations between initial oxygen saturation and respiration after accounting for species–temperature treatment combinations and repeated measurements of individuals.

Model effect estimates are expressed as the percentage change in respiration associated with a 10-percentage-point increase in initial oxygen saturation, with corresponding 95% confidence intervals.

These analyses are exploratory and do not establish causal effects of oxygen availability on respiration.

### Diagnostic figures

Supporting diagnostic figures are provided in `Figures/Oxygen_diagnostics/`.

| File | Description |
|---|---|
| `Minimum_O2_saturation.png` | Minimum oxygen saturation across temperature treatments and species. |
| `Relative_O2_depletion.png` | Distribution of relative oxygen depletion by species. |
| `Initial_O2_respiration.png` | Observed respiration rates in relation to initial oxygen saturation. |
| `Centered_O2_respiration.png` | Within-treatment-centered oxygen saturation and log-transformed respiration observations. |
| `Oxygen_model_residuals.png` | Residual and normal quantile diagnostics for the exploratory mixed-effects models. |

The fitted lines in the centered oxygen–respiration diagnostic figure represent descriptive linear trends rather than predictions from the mixed-effects models. Inferential estimates are provided in Table S5.

These diagnostic figures are supporting repository materials and are not numbered manuscript or supplementary figures.

## Acknowledgements and funding

We thank the Galápagos National Park Directorate for granting scientific investigation permit PC-36-21 to conduct this research. We also thank the Galapagos Science Center for providing resources and facilities (with special thanks to S. Sotamba, J. Sotamba, C. Vintimilla, and K. McKerr). We are grateful to the University of North Carolina at Chapel Hill and its partner institution, Universidad San Francisco de Quito (USFQ), for their support of this study, and to E. Agudo-Adriani and A. Reulbach for their assistance with field specimen collection for the thermal experiments.

This project was funded by the National Science Foundation (OCE-1737071 to JFB and OCE-2128592 to JFB and MB).

## Citation

If you use these data or analytical code, please cite the associated manuscript:

Capone HE, Silva I, Brandt M, Bruno JF. Steep thermal sensitivity coexists with sustained respiration under acute warming in Galápagos octocorals. *Marine Ecology Progress Series*.

Publication year, volume, page numbers, and DOI will be added upon publication.

Repository:
https://github.com/hecapone/Thermal_sensitivity_of_Galapagos_cnidarians

## License

The original analytical code in this repository is licensed under the
[MIT License](LICENSE-CODE).

The research data, statistical outputs, original analytical figures,
and repository documentation are licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE-DATA).

Third-party software and externally sourced materials, including separately
licensed species illustrations, remain subject to their respective licenses.

See [LICENSE](LICENSE) for additional information on the scope of these
licenses.

Users are requested to cite the associated manuscript and research
repository using the information provided in [CITATION.cff](CITATION.cff).

## Contact

For questions regarding the experimental data, analytical methods, or repository contents, please contact:

**Haley E. Capone**  
hecapone@gmail.com
