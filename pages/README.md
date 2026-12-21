## About

The National Health and Nutrition Examination Survey (NHANES), conducted by the National Center for Health Statistics (NCHS) at the Centers for Disease Control and Prevention (CDC), is a continuous, nationally representative survey of the health and nutritional status of the civilian, non-institutionalized US population. The 2011–2012 and 2013–2014 NHANES cycles included a physical activity monitor (PAM) component in which participants wore a wrist-worn accelerometer 24 hours a day for about one week. These are the only NHANES cycles with wrist-worn accelerometry, and because the device was worn through the night, they offer a population-wide view of sleep and rest-activity patterns in US youth and adults.

Investigators at the National Cancer Institute (NCI) processed the NHANES 2011–2014 raw accelerometry data with the open-source R package [GGIR](https://cran.r-project.org/package=GGIR) to derive sleep duration, timing, and continuity measures for participants aged 3–80 years. That work is described in:

> Freeman JR, Zink J, Shams-White MM, Wolff-Hughes DL, Lawrence WR, LaMunion SR, Russ DE, Almeida JS, Hong HG, Hayes HA, Saint-Maurice PF, Matthews CE. Monitoring sleep duration, timing, and continuity among US youth and adults in NHANES using actigraphy. Sleep Health. 2026 Feb;12(1):104-112. doi: 10.1016/j.sleh.2025.10.008.

A day-level summary of those results was deposited on [DataLumos as "NHANES 2011-2014 Sleep Data"](https://www.datalumos.org/datalumos/project/240826/version/V3/view) (doi: 10.3886/E240826V3).

In collaboration with the study team, the National Sleep Research Resource (NSRR) is sharing the **NSRR NHANES Accelerometry** dataset. It contains the full GGIR results from that run: part 4 sleep summaries, the GGIR part 4 and part 5 milestone data, and epoch-level part 5 time series. NSRR is also providing mirrored NHANES demographic data and an NSRR data dictionary. The goal is to give researchers epoch-, night-, and person-level outputs that they can build on, re-analyze, or link to other NHANES components without downloading and reprocessing the raw 80 Hz data. NSRR plans additional exploration and processing of the NHANES accelerometry data in the future; updates will be noted in the changelog below.

The National Sleep Research Resource is grateful to the NCI investigators for sharing these data.

## Methods

### NHANES physical activity monitor protocol

In NHANES 2011–2014, participants examined in the Mobile Examination Center (MEC) were asked to wear an ActiGraph GT3X+ (ActiGraph, Pensacola, FL) on the non-dominant wrist, all day and night, for seven full days (midnight to midnight), removing it on the morning of the ninth day. In 2011, participants aged 6 years and older were eligible; from 2012 the eligible age range was extended to 3 years and older. The device recorded triaxial acceleration at 80 Hz along with ambient light, and devices were returned by mail. In total, 14,693 participants were given a device (6,917 in 2011–2012 and 7,776 in 2013–2014).

NCHS released the raw 80 Hz accelerometer data as public-use files, organized by participant as compressed archives of hourly CSV files with a data quality control file, as well as minute-, hour-, and day-level summary files (PAXMIN, PAXHR, PAXDAY) and a header file (PAXHD). Full protocol details are in the [NHANES PAM documentation](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/PAXMIN_H.htm) and PAM Procedures Manual.

### GGIR processing

The NCI team downloaded the NHANES 2011–2014 public-use raw accelerometry files and processed them with GGIR version 3.0.0. Sleep was detected with the HDCZA algorithm (van Hees et al.), which identifies the sleep period time (SPT) window from accelerometer data without a sleep diary, and classifies sustained inactivity bouts within that window as sleep. GGIR part 4 produces night-level sleep estimates, such as sleep onset, wake time, SPT window duration, sleep duration, and wake after sleep onset. GGIR part 5 combines the part 4 sleep windows with the activity data to describe sleep and waking behavior across each day. GGIR saves the results of each part as "milestone" data in the `meta` folder (`ms4.out`, `ms5.out`). It can also save the epoch-level time series behind part 5 (`meta/ms5.outraw`), which are provided in this dataset in the `epochs` folder.

The analytic sample in Freeman et al. (2026) included 13,656 participants aged 3–80 years. Exclusions included, for example, days with fewer than 16 hours of recorded acceleration, non-wear during the sleep period, and days whose sleep window was not properly defined in GGIR part 5. **The GGIR outputs shared here are the full results of the run and do not have these analytic exclusions applied.** Users should apply their own inclusion criteria or the published ones. GGIR's own "cleaned" part 4 files exclude nights according to the GGIR settings used in the run, but this exclusion is not the same as the paper's analytic sample.

The full set of GGIR parameter values used in the run is in [config.csv](:files_path:/nhanes-freeman-2026/config.csv). For the exclusion flowchart and derived-metric definitions, see the Supplementary Methods of [Freeman et al. (2026)](https://doi.org/10.1016/j.sleh.2025.10.008) and the documentation file in the [DataLumos deposit](https://www.datalumos.org/datalumos/project/240826/version/V3/view).

### NHANES demographic data

NHANES demographic data were downloaded from the public-use Demographic Variables and Sample Weights files for 2011–2012 (DEMO_G) and 2013–2014 (DEMO_H), and are mirrored in the [/nhanes-data](:files_path:/nhanes-data) folder, combined across the two cycles. These files include the respondent sequence number (`SEQN`), age, sex, race/ethnicity, family income-to-poverty ratio, and the survey design variables and weights needed for nationally representative estimates. Users producing population estimates should follow the [NHANES analytic guidelines](https://wwwn.cdc.gov/nchs/nhanes/analyticguidelines.aspx), including use of the appropriate examination weights, strata, and primary sampling units. Notes on applying the survey design to these data are provided in the [/nhanes-documentation](:files_path:/nhanes-documentation) folder.

## Data de-identification

These data are derived from NHANES public-use files, which NCHS releases after disclosure review. No identifiers other than the NHANES respondent sequence number (`SEQN`) are included.

## Data overview

The dataset files are organized into four folders.

**[/datasets](:files_path:/datasets)** <br/> NSRR covariate datasets (CSV) and data dictionary files. These are the recommended starting point for linking participants to the GGIR outputs.

**[/nhanes-data](:files_path:/nhanes-data)** <br/> Mirrored NHANES 2011–2014 demographic data, as downloaded from NHANES.

**[/nhanes-documentation](:files_path:/nhanes-documentation)** <br/> Notes on using the NHANES complex survey design with these data.

**[/nhanes-freeman-2026](:files_path:/nhanes-freeman-2026)** <br/> The GGIR output archive from the NCI processing described in Freeman et al. (2026), plus the four GGIR part 4 sleep summary files and the GGIR configuration file as separate downloads.

### Covariate datasets (/datasets)

The [covariate dataset files](:files_path:/datasets) contain one row per NHANES participant, identified by `SEQN`.

| **File** | **Description** |
|---|---|
| **nhanes-accelerometry-dataset-0.1.0.csv** | NHANES 2011–2014 demographic variables and survey design variables, built from the NHANES demographic files |
| **nhanes-accelerometry-harmonized-dataset-0.1.0.csv** | The most frequently used variables, curated by the NSRR team to allow ready inter-operability with other NSRR datasets (e.g., [nsrr_age](:variables_path:/nsrr_age), [nsrr_sex](:variables_path:/nsrr_sex)) |

The dataset columns are described in the accompanying data dictionary files. The **variables** data dictionary file includes folder names (id), labels (display names), descriptions, and other metadata. Categorical variables also include an associated "domain" (e.g., 1=male, 2=female), which is described in the **domains** data dictionary file. Variable labels and domains were built from the NHANES source data documentation.

The history of the covariate datasets and data dictionary files has been tracked on GitHub (<https://github.com/nsrr/nhanes-accelerometry-data-dictionary>).

### NHANES source data (/nhanes-data)

- **nhanes_demo.csv**: Demographic Variables and Sample Weights for NHANES 2011–2012 (DEMO_G) and 2013–2014 (DEMO_H), combined into one file
- **nhanes_demographics_dictionary.pdf**: NHANES documentation and codebook for the demographic variables

### NHANES survey design notes (/nhanes-documentation)

- **NHANES notes regarding use of survey design.docx**: Guidance on applying NHANES sample weights, strata, and primary sampling units when making nationally representative estimates from these data

### GGIR outputs (/nhanes-freeman-2026)

**Getting started:** most sleep analyses only need the GGIR part 4 summary files. These four CSV files are posted on their own in this folder, along with the GGIR configuration file, so you don't have to download the full archive (about 7.8 GB) to use them. Download the archive only if you need the GGIR milestone data or the epoch-level time series. Reading the milestone data requires R, and the GGIR package is recommended.

| **File** | **Description** |
|---|---|
| **part4_nightsummary_sleep_cleaned.csv** | Night-level sleep summary, after GGIR cleaning |
| **part4_summary_sleep_cleaned.csv** | Person-level sleep summary, after GGIR cleaning |
| **part4_nightsummary_sleep_full.csv** | Night-level sleep summary for all nights, before GGIR cleaning |
| **part4_summary_sleep_full.csv** | Person-level sleep summary based on all nights, before GGIR cleaning |
| **config.csv** | GGIR configuration file listing every parameter value used in the run. It can be used to check or reproduce the processing. |

The archive **nhanes-freeman-2026-ggir-output.zip** (about 7.8 GB) contains the full results of the NCI GGIR v3.0.0 run on NHANES 2011–2014, including copies of the four part 4 files listed above. File names, folder structure, and column definitions follow GGIR conventions. See the [GGIR output documentation](https://wadpac.github.io/GGIR/) for a description of each file and column.

| **Folder / file** | **Description** |
|---|---|
| `part4_nightsummary_sleep_cleaned.csv` | One row per participant-night: sleep onset, wake time, SPT window duration, sleep duration, WASO, number of awakenings, and related measures. Nights are excluded according to GGIR's cleaning criteria. |
| `part4_summary_sleep_cleaned.csv` | One row per participant: averages of the cleaned night-level measures, overall and by weekday/weekend |
| `QC/part4_nightsummary_sleep_full.csv` | Night-level sleep summary for all nights, before GGIR cleaning, with data quality columns |
| `QC/part4_summary_sleep_full.csv` | Person-level sleep summary based on all nights, before GGIR cleaning |
| `config.csv` | GGIR configuration file with every parameter value used in the run (also posted separately) |
| `meta/ms4.out/` | GGIR part 4 milestone data (R data files, one per participant). These can be used to regenerate part 4 reports with different settings in GGIR. |
| `meta/ms5.out/` | GGIR part 5 milestone data (R data files, one per participant). These contain day-level sleep and time-use results for each combination of GGIR thresholds and day definitions. |
| `epochs/` | GGIR part 5 epoch-level time series (originally `meta/ms5.outraw`), one file per participant. Each epoch carries an acceleration value, SPT window and sleep classification, behavioral class, and valid/invalid status. |

The `meta` and `epochs` folders are mainly useful to researchers who want to re-run GGIR reporting steps or derive new measures from epoch-level data.

Participant identifiers in the GGIR outputs correspond to the NHANES respondent sequence number (`SEQN`). They can be joined to the NSRR covariate datasets, to the NHANES demographic file, and to any other NHANES 2011–2014 public-use file.

### Source data not included

The raw 80 Hz accelerometer data and the NHANES minute/hour/day summary files are not redistributed by NSRR. They are available directly from the [NHANES website](https://wwwn.cdc.gov/nchs/nhanes/).

## Access and usage restrictions

The NSRR NHANES Accelerometry dataset is available for both non-commercial and commercial use.

Because these data are derived from NHANES public-use files, users must also comply with the [NCHS Data User Agreement](https://www.cdc.gov/nchs/policy/data-user-agreement.html). In particular, users may use the data for statistical reporting and analysis only, and must make no attempt to learn the identity of any participant.

## Citation and acknowledgements

When using this dataset, users must cite the following publications:

> [Zhang GQ, Cui L, Mueller R, Tao S, Kim M, Rueschman M, Mariani S, Mobley D, Redline S. The National Sleep Research Resource: towards a sleep data commons. J Am Med Inform Assoc. 2018 Oct 1;25(10):1351-1358. doi: 10.1093/jamia/ocy064. PMID: 29860441; PMCID: PMC6188513.](https://pubmed.ncbi.nlm.nih.gov/29860441/)

> [Freeman JR, Zink J, Shams-White MM, Wolff-Hughes DL, Lawrence WR, LaMunion SR, Russ DE, Almeida JS, Hong HG, Hayes HA, Saint-Maurice PF, Matthews CE. Monitoring sleep duration, timing, and continuity among US youth and adults in NHANES using actigraphy. Sleep Health. 2026 Feb;12(1):104-112. doi: 10.1016/j.sleh.2025.10.008. PMID: 41266158.](https://pubmed.ncbi.nlm.nih.gov/41266158/)

> [Matthews CE, U.S. Department of Health and Human Services, National Institutes of Health, National Cancer Institute. NHANES 2011-2014 Sleep Data. Ann Arbor, MI: Inter-university Consortium for Political and Social Research [distributor], 2025-12-04. doi: 10.3886/E240826V3.](https://doi.org/10.3886/E240826V3)

Users must include the following text in any Acknowledgements section:

> The National Health and Nutrition Examination Survey is conducted by the National Center for Health Statistics, Centers for Disease Control and Prevention. GGIR processing of the NHANES 2011–2014 accelerometry data was performed by investigators at the National Cancer Institute.

> The National Sleep Research Resource was supported by the U.S. National Institutes of Health, National Heart Lung and Blood Institute (R24 HL114473, 75N92019R002, 75N92025R00007).

## Changelog

### December 2026

- Share NSRR NHANES Accelerometry dataset version 0.1.0, including NSRR covariate and harmonized datasets, GGIR v3.0.0 outputs (part 4 summaries, part 4/5 milestone data, part 5 epoch-level time series) and NHANES 2011–2014 demographic data

## References

- NHANES 2011–2014 Sleep Data (DataLumos): <https://www.datalumos.org/datalumos/project/240826/version/V3/view>
- Freeman et al. (2026), Sleep Health: <https://doi.org/10.1016/j.sleh.2025.10.008>
- NHANES 2011–2012 Physical Activity Monitor documentation: <https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2011/DataFiles/PAXMIN_G.htm>
- NHANES 2013–2014 Physical Activity Monitor documentation: <https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2013/DataFiles/PAXMIN_H.htm>
- GGIR on CRAN: <https://cran.r-project.org/package=GGIR>
- NSRR NHANES Accelerometry GitHub Documentation: <https://github.com/nsrr/nhanes-accelerometry-documentation>
- NSRR NHANES Accelerometry GitHub Data Dictionary: <https://github.com/nsrr/nhanes-accelerometry-data-dictionary>
