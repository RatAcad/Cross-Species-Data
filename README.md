# Cross-Species-Data

Trial-level behavioral data collected from multiple species participating in perceptual evidence accumulation tasks.

## Dataset for  
**"A cross-species framework for investigating perceptual evidence accumulation"**

**Citation**  
Chakravarty, S., Delgado-Sallent, C., Kane, G.A., Xia, H., Do, Q.H., Senne, R.A., Scott, B.B. (2025)  
*A cross-species framework for investigating perceptual evidence accumulation*.  
eLife 14:RP105116. DOI: [10.7554/eLife.105116.1](https://doi.org/10.7554/eLife.105116.1)

---

## Overview
This repository contains trial-level behavioral data collected from multiple species participating in perceptual evidence accumulation tasks. The dataset supports the analyses and findings reported in the above paper.

---

## Data Description
The data is provided as **tab-delimited text files (.csv)**, with each row representing one trial and columns capturing trial metadata, behavioral responses, and experimental parameters.

---

## Column Descriptions

| Column Name       | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| `name`            | Subject or animal identifier                                                |
| `session_datetime`| Date and time when the experimental session started (YYYY-MM-DD HH:MM:SS)   |
| `trial`           | Trial number within the session                                             |
| `trial_datetime`  | Date and time when the trial started (YYYY-MM-DD HH:MM:SS)                  |
| `task`            | Task type performed during the trial                                        |
| `stage`           | Experimental stage or block number                                          |
| `choice`          | Subject's choice in the trial (e.g., "left", "right")                       |
| `outcome`         | Trial outcome (e.g., "correct", "error")                                    |
| `rt`              | Reaction time for the trial in seconds                                      |
| `init_time`       | Initialization time, possibly time to initiate the trial                    |
| `correct_side`    | Correct side for the trial reward                                           |
| `lambda_left`     | Parameter lambda for the left stimulus or condition                         |
| `lambda_right`    | Parameter lambda for the right stimulus or condition                        |
| `flash_bins`      | Number of bins or time segments with flashes                                |
| `flashes_left`    | Binary or encoded representation of flashes on left side                    |
| `flashes_right`   | Binary or encoded representation of flashes on right side                   |
| `reward`          | Reward amount given                                                         |
| `training_criterion` | Training criterion or performance threshold                              |
| `label`           | Label for trial type, condition, or other categorization                    |
| `specie`          | Species of the subject (e.g., Rat, Mouse, Human)                            |
| `sex`             | Sex of the subject (e.g., Female, Male)                                     |
| `subid`           | Subject ID (sometimes same as `name`)                                       |
| `level`           | Training level or difficulty level                                          |

---

## Usage Notes
- Time fields use the format `YYYY-MM-DD HH:MM:SS`.  
- Reaction times (`rt`) and times (`init_time`) are in seconds.  
- Some fields may contain placeholders (e.g., `-100.0`) to indicate N/A values.  
- The binary strings in `flashes_left` and `flashes_right` represent sequential flashes during the trial.  

---

## Contact & Support
For questions regarding the dataset or to report issues, please contact:  

**Benjamin B. Scott**  
Email: [bbs@bu.edu](mailto:bbs@bu.edu)  

---

Please cite the corresponding paper when using this dataset.  

Thank you for your interest in our work!

