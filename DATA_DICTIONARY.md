# Data dictionary

Companion to README.md and MODEL_SPECIFICATIONS.md. Paths follow the proposed repository layout. This document describes the supplied files, not a newly processed dataset.

## Conventions

Species codes: `Pdarw` = *Pacifigorgia darwinii*; `Mplan` = *Muricea plantaginea*; `Bgran` = *Bunodosoma grande*; `Tcocc` = *Tubastraea coccinea*. Incubation IDs identify individual and nominal temperature; blank IDs contain `Bk`. Numeric summaries use finite values only, rounded to six significant digits. Missing counts are parsed empty/NA cells; infinity is counted separately. Types are inferred from CSV values, not a declared schema. Identifiers may be numeric-looking but are labels. No source data were changed.

## Dataset inventory

| File | Rows | Columns |
|---|---:|---:|
| `Cnidarians_metadata.csv` | 289 | 13 |
| `temperature_logger_2023.csv` | 5616 | 5 |
| `Raw_examples/MplanBk_5_28C.csv` | 1350 | 55 |
| `Raw_examples/Bgran_1_20C.csv` | 3317 | 55 |
| `Output/Oxygen_saturation_thresholds.csv` | 7 | 5 |
| `Output/Oxygen_respiration_joined.csv` | 260 | 33 |
| `Output/Oxygen_relative_depletion_by_species.csv` | 4 | 6 |
| `Output/Table_S5_oxygen_associations.csv` | 8 | 5 |
| `Output/Table_S4_model_selection.csv` | 36 | 10 |
| `Output/Table_rate_ANOVAs.csv` | 7 | 7 |
| `Output/Table_2.csv` | 8 | 6 |
| `Output/Oxygen_relative_depletion_trials.csv` | 260 | 22 |
| `Output/Oxygen_raw_inventory.csv` | 260 | 24 |
| `Output/Table_S3_pairwise_E.csv` | 6 | 7 |
| `Output/Oxygen_primary_thresholds.csv` | 6 | 4 |
| `Output/Table_1.csv` | 4 | 8 |
| `Output/Oxygen_model_comparisons.csv` | 4 | 10 |
| `Output/Oxygen_saturation_QC.csv` | 260 | 21 |
| `Output/Oxygen_relative_depletion_summary.csv` | 1 | 7 |
| `Output/Oxygen_window_QC.csv` | 260 | 19 |
| `Output/Oxygen_primary_70pct_check.csv` | 1 | 5 |
| `Output/Oxygen_saturation_by_temperature.csv` | 29 | 10 |
| `Output/Table_S2_habitat_comparisons.csv` | 7 | 10 |
| `Output/Table_E_summary.csv` | 4 | 7 |
| `Output/Oxygen_respiration_all_temperatures.csv` | 4 | 7 |
| `Output/Oxygen_model_diagnostics.csv` | 4 | 5 |
| `Output/Oxygen_respiration_20_32C.csv` | 4 | 9 |
| `Output/Incubation_duration_summary.csv` | 1 | 6 |
| `Output/Oxygen_saturation_overall.csv` | 1 | 13 |
| `Output/Oxygen_saturation_by_species.csv` | 4 | 14 |
| `Output/Table_S1_individual_E_Q10.csv` | 36 | 7 |
| `Output/Photo.R_full.csv` | 260 | 25 |
| `Historical_processing/AFDW_vols.csv` | 40 | 7 |
| `Historical_processing/Photo.R.csv` | 289 | 5 |

## Column definitions and observed summaries

### `Cnidarians_metadata.csv`

One row per incubation, including blanks. Volume is mL. Date and clock times are the reference for oxygen reconstruction; UTC is used as a parsing convention, not a verified field time zone.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Date` | object | Recording or observation date; see dataset notes | date | 0 | 6/12/21; 6/13/21; 6/24/21; 6/25/21 |
| `ID` | object | Incubation identifier | — | 0 | 289 distinct; e.g. Mplan_1_20C; Mplan_1_24C |
| `Chamber.Channel` | int64 | Instrument chamber/channel identifier | — | 0 | 1–10; mean 5.51557 |
| `Run` | int64 | Experimental run identifier | — | 0 | 1–4; mean 2.51903 |
| `Species` | object | Species abbreviation | — | 0 | Mplan; Pdarw; Tcocc; Bgran |
| `Temp.Cat` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.481 |
| `Start.time` | object | Incubation start time; historical formatting in processed file | time | 0 | 285 distinct; e.g. 11:37:10; 13:10:08 |
| `Stop.Time` | object | Incubation stop time; historical formatting in processed file | time | 0 | 270 distinct; e.g. 12:16:13; 13:42:27 |
| `Light_Dark` | object | Light/dark treatment | — | 0 | Dark |
| `Organism.ID` | object | Biological individual or blank identifier | — | 0 | 40 distinct; e.g. Mplan_1; Mplan_2 |
| `Volume` | int64 | Chamber volume; metadata mL, processed L | mL | 0 | 625–680; mean 659.92 |
| `AFDW` | float64 | Ash-free dry weight | g | 0 | 0–3.909; mean 1.04417 |
| `Blank` | int64 | Blank indicator (1 blank; 0 biological in metadata) | — | 0 | 0–1; mean 0.100346 |

### `temperature_logger_2023.csv`

Two independent logger series arranged side by side, not a keyed paired dataset. Date corresponds to Cerro Mundo; Date.1 to Cerro Tijeretas. The analysis reduces dates to calendar dates. Unlabeled separator retained.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Date` | object | Recording or observation date; see dataset notes | date | 200 | 39 distinct; e.g. 2023-02-02; 2023-02-03 |
| `Cerro_mundo` | float64 | Temperature at named logger site | °C | 200 | 19.5–28.6; mean 24.6941 |
| `Unnamed: 2` | float64 | Unlabeled separator column | — | 5616 | No finite values |
| `Date.1` | object | Timestamp for Cerro Tijeretas logger | date/time | 0 | 5616 distinct; e.g. 2/2/23 0:04; 2/2/23 0:14 |
| `Cerro_Tijeretas` | float64 | Temperature at named logger site | °C | 0 | 21.3–28.7; mean 25.3903 |

### `Raw_examples/MplanBk_5_28C.csv`

Representative instrument export; first line is software metadata, second line is header.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Date` | object | Recording date | date | 1 | 6/12/21; Date |
| `Time` | object | Recording clock time | time | 1 | 1349 distinct; e.g. 15:06:02; 15:06:03 |
| `Channel` | object | Instrument channel | — | 1 | 5; delta_t |
| `User` | object | Instrument user label | — | 1 | default; Device_Serial |
| `SensorID` | object | Sensor identifier | — | 1 | 844428679; Channel |
| `Sensor_Name` | object | Sensor name | — | 1 | O5; User |
| `delta_t` | object | Instrument elapsed time | min | 1 | 1349 distinct; e.g. 36.791; 36.808 |
| `Time_Unit` | object | Elapsed time unit | — | 2 | min |
| `Value` | float64 | Measured oxygen concentration | µmol/L | 2 | 204.983–216.521; mean 209.282 |
| `O2_Unit` | object | Measurement oxygen unit (first occurrence) | — | 2 | μmol/L |
| `Mode` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | Humid |
| `Phase` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 19.168–19.693; mean 19.4857 |
| `Phase_Unit` | object | Instrument unit label for Phase | — | 2 | deg |
| `Amplitude` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 176748–180305; mean 177971 |
| `Amplitude_Unit` | object | Instrument unit label for Amplitude | — | 2 | µV |
| `Temp` | float64 | Measured temperature | °C | 2 | 27.917–28.153; mean 28.0867 |
| `Temp_Unit` | object | Instrument unit label for Temp | — | 2 | °C |
| `Pressure` | float64 | Atmospheric pressure | hPa | 2 | 1012–1012; mean 1012 |
| `Pressure_Unit` | object | Instrument unit label for Pressure | — | 2 | hPa |
| `Salinity` | float64 | Instrument salinity setting | pmil | 2 | 42–42; mean 42 |
| `Salinity_Unit` | object | Instrument unit label for Salinity | — | 2 | pmil |
| `Error` | float64 | Instrument error code; zero indicates no reported error | — | 2 | 0–0; mean 0 |
| `Cal0` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 55.55–55.55; mean 55.55 |
| `Cal0_Unit` | object | Instrument unit label for Cal0 | — | 2 | deg |
| `T0` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 20–20; mean 20 |
| `T0_Unit` | object | Instrument unit label for T0 | — | 2 | °C |
| `O2Cal2nd` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 100–100; mean 100 |
| `O2_Unit.1` | object | Calibration oxygen unit (second occurrence; parser suffix) | — | 2 | %a.s. |
| `Cal2nd` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 21.96–21.96; mean 21.96 |
| `Cal2nd_Unit` | object | Instrument unit label for Cal2nd | — | 2 | deg |
| `T2nd` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 20–20; mean 20 |
| `T2nd_Unit` | object | Instrument unit label for T2nd | — | 2 | °C |
| `CalPressure` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 976–976; mean 976 |
| `CalPressure_Unit` | object | Instrument unit label for CalPressure | — | 2 | hPa |
| `f1` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0.861–0.861; mean 0.861 |
| `dPhi1` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | -0.02617–-0.02617; mean -0.02617 |
| `dkSv1` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0.00035–0.00035; mean 0.00035 |
| `dPhi2` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0–0; mean 0 |
| `dkSv2` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0–0; mean 0 |
| `m` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 13.56–13.56; mean 13.56 |
| `Cal_Mode` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | Humid |
| `SignalLEDCurrent` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 60.06–60.06; mean 60.06 |
| `User_Signal_Intensity` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 1–1; mean 1 |
| `ReferenceLEDCurrent` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 27–27; mean 27 |
| `Reference_Amplitude` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 131892–132683; mean 132203 |
| `Device_Serial` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | SABD0001000008 |
| `FwVersion` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | AAV1.0.0.11 |
| `SwVersion` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 2.1.0.443 |
| `Sensor_Type` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | PSt7-10 |
| `BatchID` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 171011-005 |
| `Calibration_Date` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 6/6/18 9:05 |
| `Sensor_Lot` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 1443-01 |
| `PreSens_Calibr` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0–0; mean 0 |
| `Battery_Voltage` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | no battery |
| `Battery_Voltage_Unit` | object | Instrument unit label for Battery_Voltage | — | 2 | V |

### `Raw_examples/Bgran_1_20C.csv`

Representative instrument export; first line is software metadata, second line is header.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Date` | object | Recording date | date | 1 | 6/25/21; Date |
| `Time` | object | Recording clock time | time | 1 | 3316 distinct; e.g. 9:03:01; 9:03:02 |
| `Channel` | object | Instrument channel | — | 1 | 1; delta_t |
| `User` | object | Instrument user label | — | 1 | default; Device_Serial |
| `SensorID` | object | Sensor identifier | — | 1 | 131367767; Channel |
| `Sensor_Name` | object | Sensor name | — | 1 | O1; User |
| `delta_t` | object | Instrument elapsed time | min | 1 | 3316 distinct; e.g. 30.755; 30.771 |
| `Time_Unit` | object | Elapsed time unit | — | 2 | min |
| `Value` | float64 | Measured oxygen concentration | µmol/L | 2 | 189.877–198.847; mean 194.248 |
| `O2_Unit` | object | Measurement oxygen unit (first occurrence) | — | 2 | μmol/L |
| `Mode` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | Humid |
| `Phase` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 22.642–23.157; mean 22.9084 |
| `Phase_Unit` | object | Instrument unit label for Phase | — | 2 | deg |
| `Amplitude` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 85695–87469; mean 86665.4 |
| `Amplitude_Unit` | object | Instrument unit label for Amplitude | — | 2 | µV |
| `Temp` | float64 | Measured temperature | °C | 2 | 20.091–20.268; mean 20.1649 |
| `Temp_Unit` | object | Instrument unit label for Temp | — | 2 | °C |
| `Pressure` | float64 | Atmospheric pressure | hPa | 2 | 1015–1016; mean 1015.63 |
| `Pressure_Unit` | object | Instrument unit label for Pressure | — | 2 | hPa |
| `Salinity` | float64 | Instrument salinity setting | pmil | 2 | 41–41; mean 41 |
| `Salinity_Unit` | object | Instrument unit label for Salinity | — | 2 | pmil |
| `Error` | float64 | Instrument error code; zero indicates no reported error | — | 2 | 0–0; mean 0 |
| `Cal0` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 51.27–51.27; mean 51.27 |
| `Cal0_Unit` | object | Instrument unit label for Cal0 | — | 2 | deg |
| `T0` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 23.34–23.34; mean 23.34 |
| `T0_Unit` | object | Instrument unit label for T0 | — | 2 | °C |
| `O2Cal2nd` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 100–100; mean 100 |
| `O2_Unit.1` | object | Calibration oxygen unit (second occurrence; parser suffix) | — | 2 | %a.s. |
| `Cal2nd` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 21.175–21.175; mean 21.175 |
| `Cal2nd_Unit` | object | Instrument unit label for Cal2nd | — | 2 | deg |
| `T2nd` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 22.423–22.423; mean 22.423 |
| `T2nd_Unit` | object | Instrument unit label for T2nd | — | 2 | °C |
| `CalPressure` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 1013–1013; mean 1013 |
| `CalPressure_Unit` | object | Instrument unit label for CalPressure | — | 2 | hPa |
| `f1` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0.861–0.861; mean 0.861 |
| `dPhi1` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | -0.02617–-0.02617; mean -0.02617 |
| `dkSv1` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0.00035–0.00035; mean 0.00035 |
| `dPhi2` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0–0; mean 0 |
| `dkSv2` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0–0; mean 0 |
| `m` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 13.56–13.56; mean 13.56 |
| `Cal_Mode` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | Humid |
| `SignalLEDCurrent` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 60.25–60.25; mean 60.25 |
| `User_Signal_Intensity` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 1–1; mean 1 |
| `ReferenceLEDCurrent` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 95–95; mean 95 |
| `Reference_Amplitude` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 292248–296879; mean 295356 |
| `Device_Serial` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | SABD0001000008 |
| `FwVersion` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | AAV1.0.0.11 |
| `SwVersion` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 3.0.3.1703 |
| `Sensor_Type` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | PSt7-10 |
| `BatchID` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 171011-001 |
| `Calibration_Date` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 6/22/21 14:41 |
| `Sensor_Lot` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 1443-01 |
| `PreSens_Calibr` | float64 | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | 0–0; mean 0 |
| `Battery_Voltage` | object | Instrument export field; not used in final oxygen calculation; exact manufacturer definition not verified | — | 2 | no battery |
| `Battery_Voltage_Unit` | object | Instrument unit label for Battery_Voltage | — | 2 | V |

### `Output/Oxygen_saturation_thresholds.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `threshold` | int64 | Oxygen saturation benchmark | % saturation | 0 | 20–80; mean 50 |
| `maintained` | int64 | Trials remaining at or above threshold | count | 0 | 94–259; mean 212.571 |
| `started_below` | int64 | Trials starting below threshold | count | 0 | 0–98; mean 26.4286 |
| `crossed_during` | int64 | Trials starting at/above threshold and falling below | count | 0 | 1–68; mean 21 |
| `total_below` | int64 | Trials with minimum below threshold | count | 0 | 1–166; mean 47.4286 |

### `Output/Oxygen_respiration_joined.csv`

Processed respiration joined to saturation by incubation ID; centered within species × nominal temperature. See processed respiration notes.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `X` | int64 | Legacy exported row index | — | 0 | 1–281; mean 141.35 |
| `individual.ID` | object | Biological individual or blank identifier | — | 0 | 36 distinct; e.g. Bgran_1; Bgran_10 |
| `ID` | object | Incubation identifier | — | 0 | 260 distinct; e.g. Bgran_1_20C; Bgran_1_24C |
| `Intercept` | float64 | Fitted oxygen concentration intercept | µmol/L | 0 | 35.4556–231.944; mean 156.268 |
| `umol.L.sec` | float64 | Signed oxygen concentration slope | µmol/L/s | 0 | -0.039924–-0.00209586; mean -0.0141396 |
| `K` | float64 | Absolute measured temperature | K | 0 | 293.034–311.382; mean 302.649 |
| `Temp.C` | float64 | Mean measured temperature | °C | 0 | 19.8835–38.2323; mean 29.499 |
| `Date` | object | Recording or observation date; see dataset notes | date | 0 | 6/25/21; 6/12/21; 6/13/21; 6/24/21 |
| `Chamber.Channel` | int64 | Instrument chamber/channel identifier | — | 0 | 1–10; mean 5.52308 |
| `Run` | int64 | Experimental run identifier | — | 0 | 1–4; mean 2.51923 |
| `Species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `Temp.Cat` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.4846 |
| `Start.time` | object | Incubation start time; historical formatting in processed file | time | 0 | 59 distinct; e.g. 7/25/23 9:03; 7/25/23 10:28 |
| `Stop.Time` | object | Incubation stop time; historical formatting in processed file | time | 0 | 44 distinct; e.g. 7/25/23 9:58; 7/25/23 11:21 |
| `Light_Dark` | object | Light/dark treatment | — | 0 | Dark |
| `Organism.ID` | object | Biological individual or blank identifier | — | 0 | 36 distinct; e.g. Bgran_1; Bgran_10 |
| `Volume` | float64 | Chamber volume; metadata mL, processed L | L | 0 | 0.625–0.677; mean 0.657681 |
| `AFDW` | float64 | Ash-free dry weight | g | 0 | 0.217–3.909; mean 1.16063 |
| `Blank` | int64 | Blank indicator (1 blank; 0 biological in metadata) | — | 0 | 0–0; mean 0 |
| `umol.sec` | float64 | Signed chamber oxygen rate | µmol/s | 0 | -0.0249525–-0.00136231; mean -0.00931476 |
| `blank.rate` | float64 | Signed blank oxygen rate | µmol/s | 0 | -0.00391133–0.00109478; mean -0.00125246 |
| `umol.sec.corr` | float64 | Blank-corrected signed chamber oxygen rate | µmol/s | 0 | -0.0233535–-0.00114539; mean -0.00806229 |
| `umol.cm2.hr` | float64 | Positive mass-normalized respiration; legacy name | µmol O₂/g AFDW/h | 0 | 7.452–65.9523; mean 27.9076 |
| `log.rate` | float64 | Natural log of mass-normalized respiration | — | 0 | 2.00848–4.18893; mean 3.21603 |
| `rate.type` | object | Rate type (R = dark respiration) | — | 0 | R |
| `sat_start` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 21.1347–106.99; mean 81.122 |
| `sat_min` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1025 |
| `sat_mean` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 15.9501–101.571; mean 76.9992 |
| `sat_end` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1148 |
| `log_resp` | float64 | Natural log of mass-normalized respiration | — | 0 | 2.00848–4.18893; mean 3.21603 |
| `sat_start_centered` | float64 | Initial saturation minus species × temperature mean | percentage points | 0 | -24.3102–27.1566; mean -6.28557e-16 |
| `log_resp_centered` | float64 | Log respiration minus species × temperature mean | — | 0 | -0.499486–0.604636; mean -3.84308e-17 |
| `sat_start_centered10` | float64 | Centered initial saturation divided by 10 | 10 percentage points | 0 | -2.43102–2.71566; mean -6.46918e-17 |

### `Output/Oxygen_relative_depletion_by_species.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 62–72; mean 65 |
| `mean_reduction` | float64 | Summary of relative oxygen concentration reduction | % | 0 | 7.44379–13.347; mean 10.4348 |
| `median_reduction` | float64 | Summary of relative oxygen concentration reduction | % | 0 | 7.27205–13.0171; mean 9.70108 |
| `min_reduction` | float64 | Summary of relative oxygen concentration reduction | % | 0 | 2.97363–5.3833; mean 4.12624 |
| `max_reduction` | float64 | Summary of relative oxygen concentration reduction | % | 0 | 14.2966–47.5115; mean 26.7452 |

### `Output/Table_S5_oxygen_associations.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `temperature_range` | object | Analysis temperature subset | — | 0 | 20–32°C; Full range |
| `term` | object | Species-specific oxygen slope coefficient label | — | 0 | SpeciesPdarw:sat_start_centered10; SpeciesMplan:sat_start_centered10; SpeciesBgran:sat_start_centered10; SpeciesTcocc:sat_start_centered10 |
| `pct_change` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | -7.74792–26.559; mean 6.13462 |
| `pct_lower` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | -17.6881–11.6929; mean -3.19448 |
| `pct_upper` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | 0.646327–43.4038; mean 16.456 |

### `Output/Table_S4_model_selection.csv`

AICc includes residual variance; infinite values are not missing and arise when criterion is undefined for sample size/parameter count.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `individual_ID` | object | Biological individual or blank identifier | — | 0 | 36 distinct; e.g. Bgran_1; Bgran_10 |
| `Species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 6–8; mean 7.22222 |
| `delta_Exponential` | int64 | Candidate AICc minus minimum candidate AICc; Inf denotes undefined/infinite criterion | — | 0 | 0–0; mean 0 |
| `delta_Gaussian` | float64 | Candidate AICc minus minimum candidate AICc; Inf denotes undefined/infinite criterion | — | 0 | 2.903–26.5738; mean 11.7086 |
| `delta_Boltzmann` | float64 | Candidate AICc minus minimum candidate AICc; Inf denotes undefined/infinite criterion | — | 1 | 25.0536–56.208; mean 44.0655 |
| `delta_Pawar` | float64 | Candidate AICc minus minimum candidate AICc; Inf denotes undefined/infinite criterion | — | 1 | 26.2456–56.0029; mean 44.7318 |
| `delta_SS_high` | float64 | Candidate AICc minus minimum candidate AICc; Inf denotes undefined/infinite criterion | — | 1 | 27.2083–56.0018; mean 44.7743 |
| `best_model` | object | Candidate with minimum AICc | — | 0 | Exponential |
| `model_type` | object | Shape category of selected model | — | 0 | Monotonic |

### `Output/Table_rate_ANOVAs.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `temp` | int64 | Nominal experimental temperature | °C | 0 | 20–36; mean 29.1429 |
| `F` | float64 | ANOVA F statistic | — | 0 | 8.32317–58.1453; mean 27.1399 |
| `p` | float64 | P-value; adjustment indicated by name or table notes | — | 0 | 4.7432e-13–0.000331913; mean 8.2494e-05 |
| `adj_r2` | float64 | Coefficient of determination (adjusted where named) | — | 0 | 0.392526–0.830456; mean 0.600122 |
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 35–36; mean 35.8571 |
| `df_resid` | int64 | Degrees of freedom | — | 0 | 31–32; mean 31.8571 |
| `p_holm` | float64 | P-value; adjustment indicated by name or table notes | — | 0 | 3.32024e-12–0.000331913; mean 0.000132746 |

### `Output/Table_2.csv`

p is Holm-adjusted for the seven temperature-specific tests; activation-energy ANOVA p is unadjusted.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Metric` | object | ANOVA response or temperature label | — | 0 | 8 distinct; e.g. Arrhenius E; Rate at 20°C |
| `df_resid` | int64 | Degrees of freedom | — | 0 | 31–32; mean 31.875 |
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 35–36; mean 35.875 |
| `adj_r2` | float64 | Coefficient of determination (adjusted where named) | — | 0 | 0.393–0.842; mean 0.6305 |
| `F` | float64 | ANOVA F statistic | — | 0 | 8.32–63.18; mean 31.645 |
| `p` | object | P-value; adjustment indicated by name or table notes | — | 0 | < 0.001 |

### `Output/Oxygen_relative_depletion_trials.csv`

Trial saturation data plus relative concentration depletion.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `ID` | object | Incubation identifier | — | 0 | 260 distinct; e.g. Bgran_1_20C; Bgran_1_24C |
| `species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `nominal_temp` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.4846 |
| `n_readings` | int64 | Number of readings in indicated recording/window | count | 0 | 425–3408; mean 1375.32 |
| `duration_min` | float64 | Elapsed duration of indicated interval | min | 0 | 7.15–56.7833; mean 22.9467 |
| `mean_temp` | float64 | Mean measured temperature | °C | 0 | 19.8837–38.2335; mean 29.4988 |
| `salinity` | int64 | Recorded salinity (instrument pmil; used as practical salinity input) | pmil | 0 | 39–42; mean 40.4885 |
| `mean_pressure` | float64 | Atmospheric pressure summary | hPa | 0 | 1011.34–1016.88; mean 1013.82 |
| `O2_start_umol_L` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 36.589–232.33; mean 156.951 |
| `O2_min_umol_L` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 19.205–213.693; mean 141.64 |
| `O2_end_umol_L` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 19.205–213.785; mean 141.677 |
| `sat_start` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 21.1347–106.99; mean 81.122 |
| `sat_min` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1025 |
| `sat_mean` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 15.9501–101.571; mean 76.9992 |
| `sat_end` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1148 |
| `sat_min_full` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1025 |
| `pct_readings_below80` | float64 | Percentage of readings below 80% saturation | % | 0 | 0–100; mean 48.4543 |
| `maintained80` | bool | All window readings ≥ 80% saturation | boolean | 0 | True; False |
| `maintained70` | bool | All window readings ≥ 70% saturation | boolean | 0 | True; False |
| `maintained60` | bool | All window readings ≥ 60% saturation | boolean | 0 | True; False |
| `maintained50` | bool | All window readings ≥ 50% saturation | boolean | 0 | True; False |
| `pct_O2_reduction` | float64 | 100 × (initial − final oxygen concentration)/initial concentration | % | 0 | 2.97363–47.5115; mean 10.4218 |

### `Output/Oxygen_raw_inventory.csv`

Biological recordings only; generated in optional reconstruction. Full recording summaries, not necessarily metadata window.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `file` | object | Raw recording filename | — | 0 | 260 distinct; e.g. Bgran_1_20C.csv; Bgran_1_24C.csv |
| `species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `nominal_temp` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.4846 |
| `n_readings` | int64 | Number of readings in indicated recording/window | count | 0 | 427–3410; mean 1377.34 |
| `O2_unit` | object | Recorded instrument unit label | — | 0 | μmol/L;  |
| `time_unit` | object | Recorded instrument unit label | — | 0 | min;  |
| `start_time` | float64 | Timestamp of indicated interval endpoint | date/time | 0 | 0–65.487; mean 18.3187 |
| `end_time` | float64 | Timestamp of indicated interval endpoint | date/time | 0 | 7.878–87.464; mean 41.2659 |
| `duration_min` | float64 | Elapsed duration of indicated interval | min | 0 | 7.155–56.79; mean 22.9473 |
| `mean_temp` | float64 | Mean measured temperature | °C | 0 | 19.8837–38.2335; mean 29.4988 |
| `temp_unit` | object | Recorded instrument unit label | — | 0 | °C;  |
| `salinity_min` | int64 | Recorded salinity (instrument pmil; used as practical salinity input) | pmil | 0 | 39–42; mean 40.4885 |
| `salinity_max` | int64 | Recorded salinity (instrument pmil; used as practical salinity input) | pmil | 0 | 39–42; mean 40.4885 |
| `salinity_unit` | object | Recorded instrument unit label | — | 0 | pmil;  |
| `pressure_min` | int64 | Atmospheric pressure summary | hPa | 0 | 1011–1016; mean 1013.65 |
| `pressure_max` | int64 | Atmospheric pressure summary | hPa | 0 | 1012–1017; mean 1014.01 |
| `pressure_unit` | object | Recorded instrument unit label | — | 0 | hPa;  |
| `O2_start` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 36.589–232.33; mean 156.951 |
| `O2_min` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 19.205–213.693; mean 141.64 |
| `O2_end` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 260 | No finite values |
| `sensor_errors` | int64 | Count of indicated validation issue | count | 0 | 2–3; mean 2.00769 |
| `conversion_failures` | int64 | Count of indicated validation issue | count | 0 | 1–2; mean 1.00769 |
| `missing_O2` | int64 | Count of indicated validation issue | count | 0 | 2–3; mean 2.00769 |
| `missing_time` | int64 | Count of indicated validation issue | count | 0 | 2–3; mean 2.00769 |

### `Output/Table_S3_pairwise_E.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Species1` | object | Species in pairwise contrast, first minus second | — | 0 | Pdarw; Mplan; Bgran |
| `Species2` | object | Species in pairwise contrast, first minus second | — | 0 | Mplan; Bgran; Tcocc |
| `mean_diff` | float64 | Activation energy, summary or pairwise difference as named | eV | 0 | 0.0287298–0.460316; mean 0.265809 |
| `t` | float64 | t statistic | — | 0 | 0.66024–14.4691; mean 7.55888 |
| `df` | int64 | Degrees of freedom | — | 0 | 16–16; mean 16 |
| `p_raw` | float64 | P-value; adjustment indicated by name or table notes | — | 0 | 1.3101e-10–0.518493; mean 0.0864421 |
| `p_bonferroni` | float64 | P-value; adjustment indicated by name or table notes | — | 0 | 7.86061e-10–1; mean 0.166827 |

### `Output/Oxygen_primary_thresholds.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `threshold` | int64 | Oxygen saturation benchmark | % saturation | 0 | 50–80; mean 66.6667 |
| `n_maintained` | int64 | Trials remaining at or above threshold | count | 0 | 88–178; mean 146.667 |
| `total` | int64 | Number of trials in subset | count | 0 | 179–179; mean 179 |
| `percentage` | float64 | Percentage of trials maintaining threshold | % | 0 | 49.162–99.4413; mean 81.9367 |

### `Output/Table_1.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Species` | object | Species abbreviation | — | 0 | P. darwinii; M. plantaginea; B. grande; T. coccinea |
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 9–9; mean 9 |
| `Q10` | float64 | Endpoint temperature sensitivity coefficient | — | 0 | 1.44–2.56; mean 1.9625 |
| `E_mean_sd` | object | Formatted mean ± SD activation energy | eV | 0 | 0.811 ± 0.078; 0.594 ± 0.055; 0.380 ± 0.118; 0.351 ± 0.055 |
| `Rate_20` | object | Formatted mean ± SD respiration at 20°C | µmol O₂/g AFDW/h | 0 | 15.99 ± 2.85; 13.58 ± 1.47; 15.54 ± 4.04; 10.43 ± 3.01 |
| `Rate_24` | object | Formatted mean ± SD respiration at 24°C | µmol O₂/g AFDW/h | 0 | 23.61 ± 5.19; 21.91 ± 1.79; 17.87 ± 2.47; 15.10 ± 5.42 |
| `Rate_28` | object | Formatted mean ± SD respiration at 28°C | µmol O₂/g AFDW/h | 0 | 32.57 ± 7.03; 21.05 ± 3.63; 22.35 ± 4.10; 19.50 ± 7.11 |
| `Rate_32` | object | Formatted mean ± SD respiration at 32°C | µmol O₂/g AFDW/h | 0 | 49.30 ± 10.05; 35.60 ± 4.34; 27.72 ± 4.27; 16.09 ± 3.94 |

### `Output/Oxygen_model_comparisons.csv`

Two nested model comparisons; likelihood-ratio statistics are absent on the first (null) row of each comparison by design.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `model` | object | Model identifier | — | 0 | m_o2_null; m_o2_full; m_o2_all_null; m_o2_all_full |
| `npar` | int64 | Number of fitted model parameters | count | 0 | 22–35; mean 28.5 |
| `AIC` | float64 | Model comparison statistic as named | — | 0 | -291.119–-204.622; mean -247.235 |
| `BIC` | float64 | Model comparison statistic as named | — | 0 | -170.561–-129.384; mean -150.235 |
| `logLik` | float64 | Model comparison statistic as named | — | 0 | 124.311–180.56; mean 152.117 |
| `deviance` | float64 | Model comparison statistic as named | — | 0 | -361.119–-248.622; mean -304.235 |
| `Chisq` | float64 | Model comparison statistic as named | — | 2 | 15.6337–18.1771; mean 16.9054 |
| `Df` | float64 | Degrees of freedom | — | 2 | 4–4; mean 4 |
| `Pr(>Chisq)` | float64 | P-value; adjustment indicated by name or table notes | — | 2 | 0.0011395–0.00355226; mean 0.00234588 |
| `temperature_range` | object | Analysis temperature subset | — | 0 | 20–32°C; Full range |

### `Output/Oxygen_saturation_QC.csv`

Reference oxygen input for default workflow. All saturation summaries except sat_min_full use metadata-defined available readings. Duration is observed window duration, not necessarily metadata duration.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `ID` | object | Incubation identifier | — | 0 | 260 distinct; e.g. Bgran_1_20C; Bgran_1_24C |
| `species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `nominal_temp` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.4846 |
| `n_readings` | int64 | Number of readings in indicated recording/window | count | 0 | 425–3408; mean 1375.32 |
| `duration_min` | float64 | Elapsed duration of indicated interval | min | 0 | 7.15–56.7833; mean 22.9467 |
| `mean_temp` | float64 | Mean measured temperature | °C | 0 | 19.8837–38.2335; mean 29.4988 |
| `salinity` | int64 | Recorded salinity (instrument pmil; used as practical salinity input) | pmil | 0 | 39–42; mean 40.4885 |
| `mean_pressure` | float64 | Atmospheric pressure summary | hPa | 0 | 1011.34–1016.88; mean 1013.82 |
| `O2_start_umol_L` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 36.589–232.33; mean 156.951 |
| `O2_min_umol_L` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 19.205–213.693; mean 141.64 |
| `O2_end_umol_L` | float64 | Initial, minimum or final oxygen concentration as named | µmol/L | 0 | 19.205–213.785; mean 141.677 |
| `sat_start` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 21.1347–106.99; mean 81.122 |
| `sat_min` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1025 |
| `sat_mean` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 15.9501–101.571; mean 76.9992 |
| `sat_end` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1148 |
| `sat_min_full` | float64 | Initial, minimum, mean, final or full-recording minimum oxygen saturation as named | % saturation | 0 | 11.1013–96.2432; mean 73.1025 |
| `pct_readings_below80` | float64 | Percentage of readings below 80% saturation | % | 0 | 0–100; mean 48.4543 |
| `maintained80` | bool | All window readings ≥ 80% saturation | boolean | 0 | True; False |
| `maintained70` | bool | All window readings ≥ 70% saturation | boolean | 0 | True; False |
| `maintained60` | bool | All window readings ≥ 60% saturation | boolean | 0 | True; False |
| `maintained50` | bool | All window readings ≥ 50% saturation | boolean | 0 | True; False |

### `Output/Oxygen_relative_depletion_summary.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 260–260; mean 260 |
| `mean_reduction` | float64 | Summary of relative oxygen concentration reduction | % | 0 | 10.4218–10.4218; mean 10.4218 |
| `median_reduction` | float64 | Summary of relative oxygen concentration reduction | % | 0 | 9.45563–9.45563; mean 9.45563 |
| `n_within12` | int64 | Trials with relative depletion ≤ indicated percentage | count | 0 | 178–178; mean 178 |
| `pct_within12` | float64 | Percentage of trials with relative depletion ≤ indicated percentage | % | 0 | 68.4615–68.4615; mean 68.4615 |
| `n_within20` | int64 | Trials with relative depletion ≤ indicated percentage | count | 0 | 248–248; mean 248 |
| `pct_within20` | float64 | Percentage of trials with relative depletion ≤ indicated percentage | % | 0 | 95.3846–95.3846; mean 95.3846 |

### `Output/Oxygen_window_QC.csv`

Biological recording timing and measurement quality checks; offsets are signed.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `ID` | object | Incubation identifier | — | 0 | 260 distinct; e.g. Bgran_1_20C; Bgran_1_24C |
| `species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `nominal_temp` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.4846 |
| `metadata_start` | object | Timestamp of indicated interval endpoint | date/time | 0 | 258 distinct; e.g. 2021-06-25 09:03:01; 2021-06-25 10:28:52 |
| `metadata_stop` | object | Timestamp of indicated interval endpoint | date/time | 0 | 244 distinct; e.g. 2021-06-25 09:58:15; 2021-06-25 11:21:54 |
| `recorded_start` | object | Timestamp of indicated interval endpoint | date/time | 0 | 258 distinct; e.g. 2021-06-25 09:03:01; 2021-06-25 10:28:52 |
| `recorded_stop` | object | Timestamp of indicated interval endpoint | date/time | 0 | 244 distinct; e.g. 2021-06-25 09:58:15; 2021-06-25 11:21:54 |
| `metadata_duration` | float64 | Elapsed duration of indicated interval | min | 0 | 7.15–86.25; mean 23.1612 |
| `recorded_duration` | float64 | Elapsed duration of indicated interval | min | 0 | 7.15–56.7833; mean 22.9467 |
| `start_offset_sec` | int64 | Recorded endpoint minus metadata endpoint | s | 0 | 0–2826; mean 11.8885 |
| `stop_offset_sec` | int64 | Recorded endpoint minus metadata endpoint | s | 0 | -255–0; mean -0.980769 |
| `n_full` | int64 | Number of readings in indicated recording/window | count | 0 | 425–3408; mean 1375.32 |
| `n_window` | int64 | Number of readings in indicated recording/window | count | 0 | 425–3408; mean 1375.32 |
| `missing_O2` | int64 | Count of indicated validation issue | count | 0 | 0–0; mean 0 |
| `missing_temp` | int64 | Count of indicated validation issue | count | 0 | 0–0; mean 0 |
| `missing_salinity` | int64 | Count of indicated validation issue | count | 0 | 0–0; mean 0 |
| `missing_pressure` | int64 | Count of indicated validation issue | count | 0 | 0–0; mean 0 |
| `sensor_errors` | int64 | Count of indicated validation issue | count | 0 | 0–0; mean 0 |
| `salinity_matches` | bool | All window salinity readings match expected species setting | boolean | 0 | True |

### `Output/Oxygen_primary_70pct_check.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 179–179; mean 179 |
| `n_at_or_above70` | int64 | Primary subset counts by minimum saturation benchmark or missingness | count | 0 | 146–146; mean 146 |
| `n_below70` | int64 | Primary subset counts by minimum saturation benchmark or missingness | count | 0 | 33–33; mean 33 |
| `pct_at_or_above70` | float64 | Primary subset percentage maintaining 70% saturation | % | 0 | 81.5642–81.5642; mean 81.5642 |
| `n_missing` | int64 | Primary subset counts by minimum saturation benchmark or missingness | count | 0 | 0–0; mean 0 |

### `Output/Oxygen_saturation_by_temperature.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `nominal_temp` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.4483 |
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 8–9; mean 8.96552 |
| `mean_start` | float64 | Summary of saturation values as named | % saturation | 0 | 45.445–95.6739; mean 81.1167 |
| `mean_min` | float64 | Mean trial minimum saturation in species-temperature group | % saturation | 0 | 37.325–89.9611; mean 73.1004 |
| `mean_sat` | float64 | Summary of saturation values as named | % saturation | 0 | 41.1021–92.3348; mean 76.996 |
| `lowest_sat` | float64 | Summary of saturation values as named | % saturation | 0 | 11.1013–85.2657; mean 63.2052 |
| `n_start_below80` | int64 | Trials with indicated initial/minimum saturation below benchmark | count | 0 | 0–9; mean 3.37931 |
| `n_min_below80` | int64 | Trials with indicated initial/minimum saturation below benchmark | count | 0 | 0–9; mean 5.72414 |
| `n_min_below50` | int64 | Trials with indicated initial/minimum saturation below benchmark | count | 0 | 0–7; mean 0.862069 |

### `Output/Table_S2_habitat_comparisons.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Temperature` | int64 | Nominal experimental temperature | °C | 0 | 20–36; mean 29.1429 |
| `n_octo` | int64 | Observations in indicated habitat group | count | 0 | 17–18; mean 17.8571 |
| `n_shallow` | int64 | Observations in indicated habitat group | count | 0 | 18–18; mean 18 |
| `mean_octo_raw` | float64 | Arithmetic mean untransformed respiration in indicated group | µmol O₂/g AFDW/h | 0 | 14.7176–47.9811; mean 34.9129 |
| `mean_shallow_raw` | float64 | Arithmetic mean untransformed respiration in indicated group | µmol O₂/g AFDW/h | 0 | 12.9846–26.6714; mean 20.7247 |
| `pct_diff_raw` | float64 | 100 × (octocoral mean − shallow mean)/shallow mean | % | 0 | 13.3465–102.65; mean 63.4563 |
| `t_stat` | float64 | t statistic | — | 0 | 1.91504–8.41663; mean 5.66211 |
| `df_welch` | float64 | Degrees of freedom | — | 0 | 25.1318–33.9362; mean 29.025 |
| `p_raw` | float64 | P-value; adjustment indicated by name or table notes | — | 0 | 2.82415e-09–0.0669343; mean 0.0114987 |
| `p_holm` | float64 | P-value; adjustment indicated by name or table notes | — | 0 | 1.97691e-08–0.0669343; mean 0.0134428 |

### `Output/Table_E_summary.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Species` | object | Species abbreviation | — | 0 | Pdarw; Mplan; Bgran; Tcocc |
| `E_mean` | float64 | Activation energy, summary or pairwise difference as named | eV | 0 | 0.350911–0.811227; mean 0.533832 |
| `E_sd` | float64 | Activation energy, summary or pairwise difference as named | eV | 0 | 0.0550684–0.118359; mean 0.0766414 |
| `E_se` | float64 | Activation energy, summary or pairwise difference as named | eV | 0 | 0.0183561–0.039453; mean 0.0255471 |
| `r2_mean` | float64 | Coefficient of determination (adjusted where named) | — | 0 | 0.65939–0.910573; mean 0.814776 |
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 9–9; mean 9 |
| `n_sig` | int64 | Number of significant individual regressions | count | 0 | 3–8; mean 6.25 |

### `Output/Oxygen_respiration_all_temperatures.csv`

Four species-specific coefficients, not 260 trial rows.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Estimate` | float64 | Estimated log-respiration slope per 10 percentage points of initial saturation | — | 0 | -0.0747216–0.218149; mean 0.0573284 |
| `Std. Error` | float64 | Standard error of coefficient | — | 0 | 0.0221618–0.0645284; mean 0.0409696 |
| `t value` | float64 | t statistic | — | 0 | -1.80442–3.38067; mean 1.13255 |
| `term` | object | Species-specific oxygen slope coefficient label | — | 0 | SpeciesPdarw:sat_start_centered10; SpeciesMplan:sat_start_centered10; SpeciesBgran:sat_start_centered10; SpeciesTcocc:sat_start_centered10 |
| `pct_change` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | -7.19982–24.3772; mean 6.49128 |
| `pct_lower` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | -14.4343–9.60067; mean -1.89536 |
| `pct_upper` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | 0.646327–41.146; mean 15.7074 |

### `Output/Oxygen_model_diagnostics.csv`

Empty convergence messages indicate no message, not missing diagnostics.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `model` | object | Model identifier | — | 0 | primary_null; primary_full; all_null; all_full |
| `singular` | bool | Random-effects singularity flag | boolean | 0 | False |
| `n_observations` | int64 | Number of observations or trials in indicated group | count | 0 | 179–260; mean 219.5 |
| `optimizer_code` | int64 | Optimizer convergence status code | — | 0 | 0–0; mean 0 |
| `convergence_messages` | float64 | Model convergence messages; empty means none reported | — | 4 | No finite values |

### `Output/Oxygen_respiration_20_32C.csv`

Four species-specific coefficients, not 179 trial rows.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Estimate` | float64 | Estimated log-respiration slope per 10 percentage points of initial saturation | — | 0 | -0.0806454–0.235539; mean 0.0492824 |
| `Std. Error` | float64 | Standard error of coefficient | — | 0 | 0.0363965–0.063753; mean 0.0517366 |
| `t value` | float64 | t statistic | — | 0 | -1.38643–3.69455; mean 0.861322 |
| `term` | object | Species-specific oxygen slope coefficient label | — | 0 | SpeciesPdarw:sat_start_centered10; SpeciesMplan:sat_start_centered10; SpeciesBgran:sat_start_centered10; SpeciesTcocc:sat_start_centered10 |
| `lower` | float64 | Wald 95% coefficient interval endpoint on log scale | — | 0 | -0.194654–0.110583; mean -0.0521214 |
| `upper` | float64 | Wald 95% coefficient interval endpoint on log scale | — | 0 | 0.0333635–0.360494; mean 0.150686 |
| `pct_change` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | -7.74792–26.559; mean 5.77796 |
| `pct_lower` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | -17.6881–11.6929; mean -4.49361 |
| `pct_upper` | float64 | Back-transformed percent respiration change or Wald 95% interval endpoint | % | 0 | 3.39263–43.4038; mean 17.2047 |

### `Output/Incubation_duration_summary.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `n` | int64 | Number of observations or trials in indicated group | count | 0 | 260–260; mean 260 |
| `mean_min` | float64 | Mean trial minimum saturation in species-temperature group | % saturation | 0 | 23.1612–23.1612; mean 23.1612 |
| `sd_min` | float64 | Summary of metadata incubation duration | min | 0 | 14.0678–14.0678; mean 14.0678 |
| `median_min` | float64 | Summary of metadata incubation duration | min | 0 | 16.875–16.875; mean 16.875 |
| `min_min` | float64 | Summary of metadata incubation duration | min | 0 | 7.15–7.15; mean 7.15 |
| `max_min` | float64 | Summary of metadata incubation duration | min | 0 | 86.25–86.25; mean 86.25 |

### `Output/Oxygen_saturation_overall.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `n_trials` | int64 | Number of observations or trials in indicated group | count | 0 | 260–260; mean 260 |
| `lowest_saturation` | float64 | Summary of saturation values as named | % saturation | 0 | 11.1013–11.1013; mean 11.1013 |
| `highest_minimum` | float64 | Summary of saturation values as named | % saturation | 0 | 96.2432–96.2432; mean 96.2432 |
| `mean_minimum` | float64 | Summary of saturation values as named | % saturation | 0 | 73.1025–73.1025; mean 73.1025 |
| `median_minimum` | float64 | Summary of saturation values as named | % saturation | 0 | 76.8122–76.8122; mean 76.8122 |
| `n_above80` | int64 | Trials maintaining ≥ 80% saturation | count | 0 | 94–94; mean 94 |
| `pct_above80` | float64 | Percentage of trials maintaining ≥ 80% saturation | % | 0 | 36.1538–36.1538; mean 36.1538 |
| `n_above70` | int64 | Trials maintaining ≥ 70% saturation | count | 0 | 173–173; mean 173 |
| `pct_above70` | float64 | Percentage of trials maintaining ≥ 70% saturation | % | 0 | 66.5385–66.5385; mean 66.5385 |
| `n_above60` | int64 | Trials maintaining ≥ 60% saturation | count | 0 | 217–217; mean 217 |
| `pct_above60` | float64 | Percentage of trials maintaining ≥ 60% saturation | % | 0 | 83.4615–83.4615; mean 83.4615 |
| `n_above50` | int64 | Trials maintaining ≥ 50% saturation | count | 0 | 235–235; mean 235 |
| `pct_above50` | float64 | Percentage of trials maintaining ≥ 50% saturation | % | 0 | 90.3846–90.3846; mean 90.3846 |

### `Output/Oxygen_saturation_by_species.csv`

Generated analytical output; see column definitions and model specifications.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `n_trials` | int64 | Number of observations or trials in indicated group | count | 0 | 62–72; mean 65 |
| `lowest_saturation` | float64 | Summary of saturation values as named | % saturation | 0 | 11.1013–73.3353; mean 41.609 |
| `highest_minimum` | float64 | Summary of saturation values as named | % saturation | 0 | 89.7393–96.2432; mean 94.1037 |
| `mean_minimum` | float64 | Summary of saturation values as named | % saturation | 0 | 66.2124–82.4857; mean 73.3402 |
| `median_minimum` | float64 | Summary of saturation values as named | % saturation | 0 | 67.9334–81.6053; mean 74.4691 |
| `n_above80` | int64 | Trials maintaining ≥ 80% saturation | count | 0 | 12–39; mean 23.5 |
| `pct_above80` | float64 | Percentage of trials maintaining ≥ 80% saturation | % | 0 | 19.3548–61.9048; mean 36.2871 |
| `n_above70` | int64 | Trials maintaining ≥ 70% saturation | count | 0 | 33–63; mean 43.25 |
| `pct_above70` | float64 | Percentage of trials maintaining ≥ 70% saturation | % | 0 | 45.8333–100; mean 67.2507 |
| `n_above60` | int64 | Trials maintaining ≥ 60% saturation | count | 0 | 48–63; mean 54.25 |
| `pct_above60` | float64 | Percentage of trials maintaining ≥ 60% saturation | % | 0 | 66.6667–100; mean 84.063 |
| `n_above50` | int64 | Trials maintaining ≥ 50% saturation | count | 0 | 56–63; mean 58.75 |
| `pct_above50` | float64 | Percentage of trials maintaining ≥ 50% saturation | % | 0 | 77.7778–100; mean 90.8538 |

### `Output/Table_S1_individual_E_Q10.csv`

Q10 missing for individual lacking the 20°C endpoint; not imputed.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `individual.ID` | object | Biological individual or blank identifier | — | 0 | 36 distinct; e.g. Pdarw_1; Pdarw_10 |
| `Species` | object | Species abbreviation | — | 0 | Pdarw; Mplan; Bgran; Tcocc |
| `E` | float64 | Activation energy, summary or pairwise difference as named | eV | 0 | 0.251419–0.910087; mean 0.533832 |
| `r2` | float64 | Coefficient of determination (adjusted where named) | — | 0 | 0.444581–0.995605; mean 0.814776 |
| `p` | float64 | P-value; adjustment indicated by name or table notes | — | 0 | 0.000123831–0.219005; mean 0.0508951 |
| `n_pts` | int64 | Number of observations in individual Arrhenius regression | count | 0 | 4–5; mean 4.97222 |
| `Q10` | float64 | Endpoint temperature sensitivity coefficient | — | 1 | 1.29648–2.99041; mean 1.97944 |

### `Output/Photo.R_full.csv`

One row per biological incubation. Volume is L. Historical Start.time and Stop.Time contain date components inconsistent with recording Date; use metadata for timing. All three previously supplied versions match the first 25 columns of the joined export after renaming its index X. The historical disabled code would export a narrower schema; this supplied dataset is the reference input.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Unnamed: 0` | int64 | Legacy exported row index | — | 0 | 1–281; mean 141.35 |
| `individual.ID` | object | Biological individual or blank identifier | — | 0 | 36 distinct; e.g. Bgran_1; Bgran_10 |
| `ID` | object | Incubation identifier | — | 0 | 260 distinct; e.g. Bgran_1_20C; Bgran_1_24C |
| `Intercept` | float64 | Fitted oxygen concentration intercept | µmol/L | 0 | 35.4556–231.944; mean 156.268 |
| `umol.L.sec` | float64 | Signed oxygen concentration slope | µmol/L/s | 0 | -0.039924–-0.00209586; mean -0.0141396 |
| `K` | float64 | Absolute measured temperature | K | 0 | 293.034–311.382; mean 302.649 |
| `Temp.C` | float64 | Mean measured temperature | °C | 0 | 19.8835–38.2323; mean 29.499 |
| `Date` | object | Recording or observation date; see dataset notes | date | 0 | 6/25/21; 6/12/21; 6/13/21; 6/24/21 |
| `Chamber.Channel` | int64 | Instrument chamber/channel identifier | — | 0 | 1–10; mean 5.52308 |
| `Run` | int64 | Experimental run identifier | — | 0 | 1–4; mean 2.51923 |
| `Species` | object | Species abbreviation | — | 0 | Bgran; Mplan; Pdarw; Tcocc |
| `Temp.Cat` | int64 | Nominal experimental temperature | °C | 0 | 20–38; mean 29.4846 |
| `Start.time` | object | Incubation start time; historical formatting in processed file | time | 0 | 59 distinct; e.g. 7/25/23 9:03; 7/25/23 10:28 |
| `Stop.Time` | object | Incubation stop time; historical formatting in processed file | time | 0 | 44 distinct; e.g. 7/25/23 9:58; 7/25/23 11:21 |
| `Light_Dark` | object | Light/dark treatment | — | 0 | Dark |
| `Organism.ID` | object | Biological individual or blank identifier | — | 0 | 36 distinct; e.g. Bgran_1; Bgran_10 |
| `Volume` | float64 | Chamber volume; metadata mL, processed L | L | 0 | 0.625–0.677; mean 0.657681 |
| `AFDW` | float64 | Ash-free dry weight | g | 0 | 0.217–3.909; mean 1.16063 |
| `Blank` | int64 | Blank indicator (1 blank; 0 biological in metadata) | — | 0 | 0–0; mean 0 |
| `umol.sec` | float64 | Signed chamber oxygen rate | µmol/s | 0 | -0.0249525–-0.00136231; mean -0.00931476 |
| `blank.rate` | float64 | Signed blank oxygen rate | µmol/s | 0 | -0.00391133–0.00109478; mean -0.00125246 |
| `umol.sec.corr` | float64 | Blank-corrected signed chamber oxygen rate | µmol/s | 0 | -0.0233535–-0.00114539; mean -0.00806229 |
| `umol.cm2.hr` | float64 | Positive mass-normalized respiration; legacy name | µmol O₂/g AFDW/h | 0 | 7.452–65.9523; mean 27.9076 |
| `log.rate` | float64 | Natural log of mass-normalized respiration | — | 0 | 2.00848–4.18893; mean 3.21603 |
| `rate.type` | object | Rate type (R = dark respiration) | — | 0 | R |

### `Historical_processing/AFDW_vols.csv`

Specimen-level historical mass and volume measurements; not read by the active Rmd. Retain original header `Blank ` (trailing space). Exact weighing and displacement protocol not verified.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Species.Fullname` | object | Full species name | — | 0 | Muricea plantaginea; Pacifigorgia darwinii; Tubastraea coccinea; Bunodosoma grandis |
| `Organism.ID` | object | Biological individual or blank identifier | — | 0 | 40 distinct; e.g. Mplan_1; Mplan_2 |
| `Blank ` | float64 | Historical blank flag; blank cells retained as supplied | — | 36 | 1–1; mean 1 |
| `Initial.Volume.ml` | int64 | Initial specimen volume (historical label; measurement protocol not verified) | mL | 0 | 0–55; mean 19.675 |
| `Pre.Dry.Burn` | float64 | Pre-burn mass (historical label) | g | 0 | 0–48.177; mean 7.53432 |
| `Post.Burn` | float64 | Post-burn mass (historical label) | g | 0 | 0–44.268; mean 6.52548 |
| `AFDW` | float64 | Ash-free dry weight | g | 0 | 0–3.909; mean 1.00885 |

### `Historical_processing/Photo.R.csv`

Historical slope estimates for biological and blank recordings. The disabled extraction writes Output/Photo.R.csv; the archived copy is not required for the default workflow.

| Column | Observed type | Definition | Units | Missing | Observed summary |
|---|---|---|---|---:|---|
| `Unnamed: 0` | int64 | Legacy exported row index | — | 0 | 1–289; mean 145 |
| `ID` | object | Incubation identifier | — | 0 | 289 distinct; e.g. Bgran_1_20C; Bgran_1_24C |
| `Intercept` | float64 | Fitted oxygen concentration intercept | µmol/L | 0 | 35.4556–243.03; mean 158.896 |
| `umol.L.sec` | float64 | Signed oxygen concentration slope | µmol/L/s | 0 | -0.039924–0.00160997; mean -0.0129051 |
| `Temp.C` | float64 | Mean measured temperature | °C | 0 | 19.8835–38.2323; mean 29.4944 |

## Instrument and provenance limitations

The two representative PreSens files contain duplicate `O2_Unit` headers; the second is shown as `O2_Unit.1` by the CSV parser. The Rmd uses the first for measurement units. Manufacturer-specific calibration and electronics fields are retained without invented definitions. The examples are not a full audit of all 289 recordings. Historical species-organized files and rate-estimation files were not supplied in this ZIP. `Oxygen_diagnostic_models.rds` is a serialized list of four fitted models, not a CSV; its structure is documented in the Rmd, but its binary contents were not inspected here.
