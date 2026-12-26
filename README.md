# EEG_FAMvs.IMW (Matiz et al., 2019)

**Not ready for publication.** Each of the 12 recordings holds TWO participants recorded at the same time: channels without a suffix belong to one person and channels ending in `b` to the other (upstream files `coppia1`..`coppia12`, "coppia" = pair). The `sub-` labels therefore identify pair recordings, not individuals, and need to be split in a reconversion. EOG and ECG channels are currently typed as EEG.

EEG from the upstream GIN release of Matiz et al. (2019) on focused-attention mindfulness meditation (FAM) and instructed mind wandering (IMW). The paper reports 32 participants; these 12 files hold 24. Each file has 64 channels (32 per person) sampled at 250 Hz. The BIDS task label is `rest`; upstream marker comments are in `*_events.tsv`.

Source: https://gin.g-node.org/muec79/EEG_FAMvs.IMW, DOI: https://doi.org/10.12751/g-node.c8de9a.

## Ethics

Quoted from Matiz et al. (2019), https://doi.org/10.1371/journal.pone.0210862:

> Participants gave written, informed consent to participate in the research. The study was performed in accordance with the 1964 Declaration of Helsinki and its procedures were approved by the Ethics Committee of Azienda Ospedaliera Universitaria “Santa Maria della Misericordia” in Udine.

## License

CC0-1.0. See [LICENSE](LICENSE).

## Directory layout

```text
dataset_description.json
LICENSE
README.md
CHANGES
participants.tsv
participants.json
sub-01/ through sub-12/
├── sub-*/sub-*_scans.tsv
└── eeg/
    └── sub-*_task-rest_{channels.tsv,eeg.eeg,eeg.json,eeg.vhdr,eeg.vmrk,events.json,events.tsv}
derivatives/neuralreport/
├── README.md
├── dataset_description.json
├── report.html
└── summary.json
```

Only the top-level files, `sub-01/` through `sub-12/`, and `derivatives/neuralreport/` exist in this repository; no conversion scripts or raw source directories are included.

## License

Upstream GIN license file: https://gin.g-node.org/muec79/EEG_FAMvs.IMW/raw/master/LICENSE
