[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001675-blue)](https://doi.org/10.82901/nemar.nm001675)

# ear-EEG dataset for AAD task in Multiple-speaker environment

This derivative contains continuous 20-channel ear-EEG from 16 participants attending to speech in a four-speaker environment. The source paper describes common-average rereferencing; this conversion applies no additional rereferencing, filtering or resampling.

## Source, scope and reconciliation

Pinned source: https://doi.org/10.5281/zenodo.10803261, CC-BY-4.0. All 16 source Poly5 recordings are converted at their header sampling rate of 500 Hz. Each source file has 52 channels. The first 20 UNI channels are selected exactly as the authors' cuteeg.m does (EEG.data(21:end,:)=[]). The remaining 32 channels, including unused UNI, bipolar, auxiliary and device-status channels, are omitted from the signal files; the TRIGGERS channel is represented by event transitions. This channel selection follows the source code at commit 0c51a761af1eef987fbf5868b195fcbf688dd8f1, https://github.com/zhl486/Ear_EEG_code/tree/0c51a761af1eef987fbf5868b195fcbf688dd8f1.

The paper reports 16 participants; the tree contains 16 participant labels and 16 BrainVision recordings. All native Poly5 files and 16 Record.xses session metadata files are excluded from the release. No source archive, code archive or speech audio is included. The referenced scalp-EEG dataset is a separate source and is not included.

## Signals and events

Acquisition and deposited sampling rates are 500 Hz. Source channel names UNI 01–UNI 20 are retained without assigning undocumented electrode-position labels. Units are µV, verified from each Poly5 channel header. Numeric signal values and sample counts are preserved exactly in float32 BrainVision data. Total duration measured from the converted signal headers is 19.657083333 hours. These are full continuous files, including time outside experimental trials; this differs from the paper's analyzed 40 one-minute trials per participant.

Task auditoryattention denotes selective attention to speech from one of four directions as described in the paper. The 2602 event rows preserve raw TRIGGERS values at transitions and the initial state. Values have not been mapped to attention directions, and the source analysis code's manual event corrections are not applied. No behavioral label or event meaning is inferred.

## Ethics and privacy

Before the experiments, subjects were briefed on the procedure and the objectives, given informed consent in accordance with a protocol approved by the Peking University Institutional Review Board.

The statement is quoted from the dataset's own paper, https://arxiv.org/abs/2409.08710 (published as https://doi.org/10.1109/ICASSP49660.2025.10890810). Source recording timestamps, device session identifiers and native session XML are omitted. BrainVision files contain no recording date or participant metadata.

## License

Creative Commons Attribution 4.0 International (CC-BY-4.0): https://creativecommons.org/licenses/by/4.0/legalcode
