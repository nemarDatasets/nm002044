# EEG_FAMvs.IMW: EEG recordings during performance of focused attention mindfulness meditation and instructed mind wandering

Raw EEG from 24 experienced mindfulness meditators who did focused attention mindfulness meditation (FAM) and instructed mind wandering (IMW). The data come from the study by Matiz et al. (2019), "Spontaneous eye movements during focused-attention mindfulness meditation", https://doi.org/10.1371/journal.pone.0210862.

## Contents

- 24 subjects, 24 recordings, one continuous recording per subject, no sessions.
- 32 channels per subject at 250 Hz: 29 EEG, 1 EOG and 2 ECG, in BrainVision format.
- 11.16 hours of acquisition. Two people were recorded at a time, so the 24 recordings add up to 22.32 hours of single-person data.

## Paired recordings

The authors recorded two people simultaneously with one 64-channel setup, and each upstream file holds both. Here each file is split into its two members, so one `sub-` label is one person. `sub-01` to `sub-12` have the channels that carry no suffix upstream, and `sub-13` to `sub-24` have the channels whose upstream names end in `b` (the suffix is dropped here). Partners are `sub-NN` and `sub-(NN+12)`: `sub-01` was recorded with `sub-13`, `sub-02` with `sub-14`, and so on. Partners share the same time axis and the same events. The split only separates channels; the 16-bit sample values are unchanged.

## Task

The task label `FAMIMW` covers both tasks, because each recording runs through the whole session. In FAM, participants attended to the sensations of the air going in and out of the nose. In IMW, they remembered or imagined past or future events. The paper describes 7-minute blocks with eyes closed, each task being done once with the pair side by side and once in separate rooms, with the order counterbalanced across pairs.

## Events

`*_events.tsv` holds the upstream markers except the opening `New Segment` marker at the first sample of each file, which marks only the start of the recording and stays in the `.vmrk` file. `New Segment/` marks where recording resumed after a pause; the pauses themselves are not in the signal, so time runs on without a gap. `Comment/...` entries are short notes typed by the operator, kept as upstream, including spelling variants such as `mfn`, `mnf` and `mns`; only trailing spaces are trimmed in the event tables. Upstream provides no key for these notes, so they are not translated into conditions here. Some of them, such as `musica` and `mtt noise`, refer to blocks the paper does not describe. The `value` codes were assigned during conversion and are listed in `*_events.json`.

## Acquisition

BrainAmp MR amplifier (Brain Products) with BrainVision Recorder, a BrainCap with 10/20 positions plus extra 10/10 positions, and a reference on the midline between FP1, FP2 and Fz, 2 cm from Fz. The EOG electrode was above the right outer canthus and the ECG electrodes were on the shoulders. The file headers list Recorder software filters of 0.1 s (low cutoff) and 70 Hz (high cutoff). No other filtering, re-referencing or artifact removal was applied in this conversion.

## What is not included

- The paper reports 32 participants in 16 pairs. The upstream repository holds recordings for 12 pairs, and all 12 are converted here.
- Upstream also has a table with age and meditation practice per pair member, and derived eye-movement power spectra in MATLAB files. They are not included. The table does not say which pair member belongs to which channel set, so the age column in `participants.tsv` is `n/a`.
- Channel `status` is `n/a`: the paper mentions a few faulty channels but upstream does not list them. Some channels hold a constant value for stretches of 10 s or more; the longest case is `Ekg2` in `sub-14`, for about 13.5 minutes between 1660 s and 2470 s.
- Acquisition dates and clock times are removed from the headers, markers and scans files in this version.

## Source

Upstream repository: https://gin.g-node.org/muec79/EEG_FAMvs.IMW, converted from commit `5811bd271107a84553f5b6977d630419594f9d36`. The repository belongs to Alessio Matiz, first author of the paper, who made all of its file uploads. It names no other creators, so this is the only name in `Authors`; the full author list of the study is in the paper. The first part of the dataset title is the upstream repository name and the rest is taken from its description.

## Ethics

Quoted from Matiz et al. (2019), https://doi.org/10.1371/journal.pone.0210862:

> Participants gave written, informed consent to participate in the research. The study was performed in accordance with the 1964 Declaration of Helsinki and its procedures were approved by the Ethics Committee of Azienda Ospedaliera Universitaria “Santa Maria della Misericordia” in Udine.

## License

CC0-1.0, as in the upstream license file https://gin.g-node.org/muec79/EEG_FAMvs.IMW/raw/master/LICENSE. See [LICENSE](LICENSE).

## Quality report

`derivatives/neuralreport/` holds an automated quality summary (`report.html`, `summary.json`).
