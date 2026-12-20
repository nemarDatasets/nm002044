# EEG_FAMvs.IMW (Matiz et al., 2019)

EEG recordings from the upstream GIN release of the study by Matiz et al. (2019), covering focused-attention mindfulness meditation (FAM) and instructed mind wandering (IMW). The full study included 32 subjects; this release contains 12 recordings from 12 subjects (`sub-01` through `sub-12`), totaling 11.4 hours. Each recording has 64 EEG channels sampled at 250 Hz. The BIDS task is `rest`; FAM and IMW segments are marked in each recording's `*_events.tsv` and described in its `*_events.json`.

Source: https://gin.g-node.org/muec79/EEG_FAMvs.IMW, DOI: https://doi.org/10.12751/g-node.c8de9a.

## Ethics

All procedures performed in studies involving human participants were in accordance with the ethical standards of the institutional and/or national research committee and with the 1964 Helsinki declaration and its later amendments or comparable ethical standards, and the study procedures were approved by the Ethics Committee of Azienda Ospedaliera Universitaria 'Santa Maria della Misericordia' in Udine. Written informed consent was obtained from all participants.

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
