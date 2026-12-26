[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002044-blue)](https://doi.org/10.82901/nemar.nm002044)

# EEG of Focused-Attention Mindfulness Meditation and Instructed Mind Wandering

This raw EEG dataset covers 24 participants who performed focused attention mindfulness meditation (FAM) and instructed mind wandering (IMW). The data come from the study by Matiz et al. (2019), "Spontaneous eye movements during focused-attention mindfulness meditation", https://doi.org/10.1371/journal.pone.0210862.

## Contents

- 24 subjects, 24 recordings, one recording per subject without BIDS session labels.
- 32 channels per subject at 250 Hz: 29 EEG, 1 EOG and 2 ECG, in BrainVision format.
- 11.16 hours of acquisition. Two people were recorded at a time, so the 24 recordings add up to 22.32 hours of single-person data.

## Paired recordings

The authors recorded two people simultaneously with one 64-channel setup. Each source file contains two sets of 32 channels, distinguished by a trailing `b` on the second set. Each BIDS recording contains one set with the suffix removed where applicable. The two people in a pair share a time axis and events. Recombining the two sets of 16-bit samples reproduces the source EEG checksum for all 12 pairs.

The paper describes a 31-electrode EEG cap. Each deposited channel set contains 29 EEG signals, one EOG signal and two ECG signals. The channel tables describe the signals present in the files. The paper describes additional offline filtering, average referencing and independent component analysis for its statistical analyses. This conversion uses the original acquisition files.

## Task

The task label `FAMIMW` covers both tasks, because each recording runs through the whole session. In FAM, participants attended to the sensations of the air going in and out of the nose. In IMW, they remembered or imagined past or future events. The paper describes 7-minute blocks with eyes closed, each task being done once with the pair side by side and once in separate rooms, with the order counterbalanced across pairs.

## Events

The 24 event tables contain 370 rows in total, counting shared events once per participant. Each `*_events.tsv` holds the upstream markers except the opening `New Segment` marker at the first sample of each file, which marks only the start of the recording and stays in the `.vmrk` file. `New Segment/` marks where recording resumed after a pause. The pauses themselves are not in the signal, so time runs on without a gap. `Comment/...` entries are short notes typed by the operator, kept as upstream, including spelling variants such as `mfn`, `mnf` and `mns`. Only trailing spaces are trimmed in the event tables. Upstream provides no key for these notes, so they are not translated into conditions here. The paper does not define labels such as `musica` and `mtt noise`. The `value` codes were assigned during conversion and are listed in `*_events.json`.

## Acquisition

BrainAmp MR amplifier (Brain Products) with BrainVision Recorder, a BrainCap with 10/20 positions plus extra 10/10 positions, and a reference on the midline between FP1, FP2 and Fz, 2 cm from Fz. The EOG electrode was above the right outer canthus and the ECG electrodes were on the shoulders. The file headers list Recorder software filters of 0.1 s (low cutoff) and 70 Hz (high cutoff). No other filtering, re-referencing or artifact removal was applied in this conversion.

## What is not included

- The paper and the GIN README describe 32 participants. The pinned GIN tree contains 12 paired recordings covering 24 people. All 12 are included. The other four pairs have no recording files in that tree.
- The conversion excludes one CSV table of participant characteristics, six MATLAB spectral analysis files and 24 auxiliary files (12 `.ehst2` and 12 `.hfinf2`). The table does not say which pair member belongs to which channel set, so the age column in `participants.tsv` is `n/a`.
- Channel `status` is `n/a`: the paper mentions a few faulty channels but upstream does not list them. Some channels hold a constant value for stretches of 10 s or more. The longest case is `Ekg2` in `sub-14`, for about 13.7 minutes from 1652 s to 2473 s.

## Privacy

The 24 recordings in this release omit acquisition dates and clock times from BrainVision headers, marker files and scan tables. Two earlier Git commits retain the same 12 original marker files with 103 acquisition timestamps in total across those files.

## Source

Alessio Matiz, [EEG_FAMvs.IMW](https://gin.g-node.org/muec79/EEG_FAMvs.IMW), GIN, commit `5811bd271107a84553f5b6977d630419594f9d36` (12 October 2018). The [paper’s Data Availability statement](https://doi.org/10.1371/journal.pone.0210862) points to this repository. The [source README](https://gin.g-node.org/muec79/EEG_FAMvs.IMW/raw/master/README.md) gives the short title above and describes the 32-person study. The BIDS title spells out both tasks. The 12 pairs available in that commit account for 24 of the 32 participants.

## Ethics

Quoted from Matiz et al. (2019), https://doi.org/10.1371/journal.pone.0210862:

> Participants gave written, informed consent to participate in the research. The study was performed in accordance with the 1964 Declaration of Helsinki and its procedures were approved by the Ethics Committee of Azienda Ospedaliera Universitaria “Santa Maria della Misericordia” in Udine.

## License

The [GIN license](https://gin.g-node.org/muec79/EEG_FAMvs.IMW/raw/master/LICENSE) begins “Creative Commons CC0 1.0 Universal”. The corresponding SPDX identifier is `CC0-1.0`. This distribution includes the [standard CC0 text](LICENSE).

The README and license links above follow the master branch. To verify the title and license at the exact revision used here, run these commands in a Git clone of the source repository.

```sh
git show 5811bd271107a84553f5b6977d630419594f9d36:README.md
git show 5811bd271107a84553f5b6977d630419594f9d36:LICENSE
```

## Quality report

`derivatives/neuralreport/` holds an automated quality summary (`report.html`, `summary.json`).
