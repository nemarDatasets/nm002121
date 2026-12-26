[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002121-blue)](https://doi.org/10.82901/nemar.nm002121)

# M_Robot (Pérez-Arenas et al., 2026)

## Overview

This BIDS dataset contains 48 participants (`sub-01` through `sub-48`), 0 sessions, and 48 EDF EEG recordings for `task-robot`. The recordings have a total duration of exactly 11.299167 hours, a sampling rate of 128 Hz, and two per-recording channel counts: 114 channels in 4 recordings (`32` scalp `EEG` + `82` `MISC` Emotiv telemetry/contact-quality/marker channels) and 116 channels in 44 recordings (`32` scalp `EEG` + `84` `MISC` Emotiv telemetry/contact-quality/marker channels).

## Task and event timing

`task-robot` was an emotional face categorization and evaluation task contrasting human and robotic faces in a 2 x 2 design: agent type (human, robot) x emotional expression (happy, neutral). Participants first completed robot-attitude questionnaires, including the Spanish Negative Attitudes toward Robots Scale (NARS). They then viewed 120 color face images in pseudo-randomized order across 2 consecutive experimental blocks, after a 10-picture practice session. Each image was shown once, for 30 trials per condition (`human-happy`, `human-neutral`, `robot-happy`, and `robot-neutral`). The 60 human images (30 happy, 30 neutral; 30 female, 30 male) were frontal views on a white background from the Chicago Face Dataset. The 60 robotic images (30 happy, 30 neutral) showed the SimaRobot social robot in magenta, red, blue, and green case colors and were edited in Krita v4.4 to match size, lighting, white background, and 0° frontal perspective.

Participants sat approximately 60 cm from a 60 Hz monitor (`1707 x 1067` px) in a quiet, dimly lit room. Each trial showed a central fixation cross for approximately 1000 ms, with jitter up to +/-500 ms on a subset of trials, then the face for 2000 ms, followed by two continuous visual analog scales (VAS). Participants rated likability (1 = dislike very much, 10 = like very much) and perceived emotional valence (1 = sad, 10 = happy) using the keyboard, with up to 3500 ms per response.

The 48 continuous EDF recordings are named `MRS_02` through `MRS_53` in the upstream Mendeley Data v1 release (`doi:10.17632/7rydn8vpnd.1`) and are mapped sequentially to `sub-01` through `sub-48`. Each participant has one continuous recording covering both experimental blocks and no BIDS session folder. The associated paper analyzes `n = 46` participants, but the upstream release provides 48 recordings; it does not identify which 2 recordings were excluded and provides no behavioral log, condition-to-code lookup table, or exclusion crosswalk.

All 48 `*_events.tsv` files are header-only (`0` event rows: `onset`, `duration`, `trial_type`). The EDF files contain `0` EDF+ annotations (TAL) and `0` nonzero samples on `MARKER_HARDWARE`. Stimulus/trigger timing is instead embedded in Emotiv marker telemetry channels inside each EDF: `MarkerIndex`, `MarkerType` (integer value `1`), and `MarkerValueInt`. These contain nonzero discrete marker impulses in all 48 EDF files: 120 impulses in 44 recordings, 118 in `sub-02`, and 121 in `sub-05`, `sub-06`, and `sub-10`, with `MarkerValueInt` codes `[11, 12, 14, 21, 22]`. Because the upstream release provides no codebook mapping these numeric codes to experimental conditions or VAS ratings, the telemetry triggers were not copied into `*_events.tsv` rather than assigning guessed labels.

## Data collection and channel differences

Data were collected with a wireless, gel-based Emotiv EPOC FLEX 32-channel EEG system using Ag/AgCl sintered gel sensors with CMS/DRL references. Recordings were made in EmotivPRO v3.4.1, internally digitized at 2048 Hz, passed through a 5th-order sinc 50 Hz notch and low-pass filter, and down-sampled to 128.0 Hz, with an effective bandwidth of 0.16–43 Hz. Each participant has one single-session continuous EDF recording covering the two experimental blocks; the 48 recordings total 11.299167 hours.

All recordings contain 32 scalp EEG channels plus Emotiv MISC telemetry, contact-quality (`CQ_*`), and EEG-quality (`EQ_*`) channels. The 44 recordings with 116 channels (`sub-01`–`sub-04`, `sub-06`, `sub-07`, `sub-09`–`sub-11`, `sub-13`, and `sub-15`–`sub-48`) have 32 EEG + 84 MISC channels. Their two extra MISC channels are the original-timestamp channels `OR_TIME_STAMP_s` and `OR_TIME_STAMP_ms`, giving 20 non-electrode telemetry channels + 32 EEG + 32 `CQ_*` + 32 `EQ_*` = 116. This 114-versus-116 channel difference is strictly due to the presence or omission of those two original-timestamp channels. Only `sub-01` and `sub-02` use the 32-channel scalp montage `FCz, FC3, FC4, FT7, FT8, CPz, CP3, CP4, TP7, TP8, PO7, PO8`, with matching `CQ_*` and `EQ_*` channels (`CQ_OVERALL`).

The four recordings with 114 channels (`sub-05`, `sub-08`, `sub-12`, and `sub-14`) omit `OR_TIME_STAMP_s` and `OR_TIME_STAMP_ms`, giving 18 non-electrode telemetry channels + 32 EEG + 32 `CQ_*` + 32 `EQ_*` = 114. Independently of that telemetry difference, the other 46 recordings—42 of the 116-channel recordings (`sub-03`, `sub-04`, `sub-06`, `sub-07`, `sub-09`–`sub-11`, `sub-13`, and `sub-15`–`sub-48`) plus all four 114-channel recordings—use the alternate 12-electrode scalp montage `FC1, FC2, FC5, FC6, FT9, FT10, CP1, CP2, CP5, CP6, PO9, PO10`, matching Section 2.4 of the paper. Their matching contact-quality channels are named `CQ_OVERALL` in `sub-03`–`sub-21` and `CQ_Overall` in `sub-22`–`sub-48`.

## Source

This dataset was converted from Mendeley Data v1 (DOI [10.17632/7rydn8vpnd](https://doi.org/10.17632/7rydn8vpnd); URL https://data.mendeley.com/datasets/7rydn8vpnd).

## Citation and ethics

Please cite Pérez-Arenas, Xaviera; Rivera-Rei, Álvaro A.; Huepe, David; and Soto, Vicente (2026), *Brain Sciences*, [doi:10.3390/brainsci16010009](https://doi.org/10.3390/brainsci16010009), [PMC12838787](https://pmc.ncbi.nlm.nih.gov/articles/PMC12838787/), and the Mendeley Data dataset above. (`Authors` in `dataset_description.json` includes all four paper co-authors from `doi:10.3390/brainsci16010009`, whereas DataCite's Mendeley Data record `10.17632/7rydn8vpnd` lists only two creators: `Angélica, Xaviera` and `Soto, Vicente`.)

The approval of all ethical and experimental procedures and protocols was granted by the Adolfo Ibáñez University Ethical Committee (N°13/2022) on 9 May 2022 and was conducted in accordance with Chilean national regulations and institutional requirements. Informed consent was obtained from all subjects involved in the study.

License: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

## Directory layout

```text
README
LICENSE
dataset_description.json
participants.tsv
participants.json
CHANGES
derivatives/
  neuralreport/
    README.md
    dataset_description.json
    report.html
    summary.json
sub-01/ ... sub-48/
  eeg/
    sub-XX_task-robot_eeg.edf
    sub-XX_task-robot_eeg.json
    sub-XX_task-robot_channels.tsv
    sub-XX_task-robot_events.tsv
```
