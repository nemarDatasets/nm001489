[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001489-blue)](https://doi.org/10.82901/nemar.nm001489)

# An fNIRS dataset for multimodal speech comprehension in normal hearing individuals and cochlear implant users

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1038%2Fs41597--025--05654--w-blue)](https://doi.org/10.1038/s41597-025-05654-w)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Understanding cortical processing in cochlear implant (CI) users is crucial for improving speech rehabilitation outcomes. Functional near-infrared spectroscopy (fNIRS) provides a non-invasive, implant-compatible method for assessing cortical activity during speech comprehension. This is a [...]


## Citation and contact

Andras Balint, Wilhelm Wimmer, Christian Rummel, Marco Caversaccio, Stefan Weder. "An fNIRS dataset for multimodal speech comprehension in normal hearing individuals and cochlear implant users". https://doi.org/10.5061/dryad.crjdfn3g9. This deposit is a BIDS conversion of that release.

## Source

- Repository: dryad (dryad:10.5061/dryad.crjdfn3g9)
- Dataset DOI: https://doi.org/10.5061/dryad.crjdfn3g9
- URL: https://doi.org/10.5061/dryad.crjdfn3g9
- Creators (repository metadata): Bálint, András; Wimmer, Wilhelm; Rummel, Christian; Caversaccio, Marco; Weder, Stefan
- Publication year: 2025
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.1038/s41597-025-05654-w (An fNIRS dataset for Multimodal Speech Comprehension in Normal Hearing Individuals and Cochlear Implant Users) [paper link (confirmed, repo;reverse;title)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC0-1.0, matching the open licence stated by the source repository.
- Ethics approvals recorded in dataset_description.json: received approval from the local ethics committee (KEK-Bern, BASED-ID 2020-02978).


## At a glance

- 72 participant(s); 72 SNIRF recording(s); task(s): full; device (sidecar): Shimadzu FOIRE-3000; sampling 14.2857 Hz (details in Conversion below).

## Contents of this copy

- Recordings converted: 72 of 72 selected (snirf files in the release); subjects: 72; total duration: 32.0 h.
- fNIRS recording files found by the census, by format: {'snirf': 72}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'m': 1, 'ipynb': 1, 'xlsx': 1, '': 1, 'yml': 1, 'py': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): full.
- Device (census): Shimadzu.
- Wavelengths (census, nm): 780; 805; 830.

## Participants

- participants.tsv lists the 72 converted subjects. Columns sex, hand, PTA_dBHL, SRT_dBSNR, WRS, age_group come from the source participants.tsv or the recording file headers (72 subjects).
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The dataset comprises 72 participants, including 46 CI users with varying levels of speech understanding and 26 NH controls."
- Census value, population: CI users, normal-hearing controls (source: paper (gold)).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 72 of 72 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: ShortChannelCount moved to ShortChannelCountNote (no short_channel column); source coordsystem unit m differs from SNIRF LengthUnit mm; LengthUnit kept.

## Optode positions

- optodes.tsv and coordsystem.json are copied from the source BIDS sidecars (coordinate system and units as stated there). The probe positions inside the SNIRF files are in another frame and are left as released; use the BIDS sidecars for the positions.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 4308 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 72 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- Condition labels found by the census (in the release files; not necessarily in events.tsv): ANStim; AStim; AVStim; VStim; Question; RightAnswer; startorstop; WrongAnswer; NSAnswer.

## Source data, conversion provenance and quality checks

- **Quality checks**: All `72` SNIRF files open with `mne.io.read_raw_snirf` (`14.2857 Hz`, `117` channels across `39` source-detector pairs x `3` wavelengths `780/805/830 nm`). Automated QC output is stored under `derivatives/neuralreport/`.
- Paper (not included as PDF: licence/availability): https://doi.org/10.1038/s41597-025-05654-w

## Paper and verification

- Data descriptor: András Bálint (first author) (2025). An fNIRS dataset for Multimodal Speech Comprehension in Normal Hearing Individuals and Cochlear Implant Users. Scientific Data. https://doi.org/10.1038/s41597-025-05654-w
- Association with this dataset: confirmed (data statement: data descriptor; data on Dryad (ref 55) in BIDS; the Dryad record crjdfn3g9 carries the descriptor's title / deposit ReferencesAndLinks doi:10.5 [...]; N: 72 participants (46 CI users, 26 NH controls) / deposit 72 sub-* folders; task: multimodal (audio, visual, audiovisual) speech comprehension task, ten blocks / deposit TaskName full (72 recordings); device: Shimadzu FOIRE-3000, 16 sources, 16 detectors, 780/805/830 nm, 14 Hz, 3 short channels / deposit Shimadzu FOIRE-3000, 16 src, 16 det, 39 pairs, 780/805/ [...]; authors: Balint A., Wimmer W., Rummel C., Caversaccio M., Weder S. (Bern) / deposit same author list).
- Data descriptor comparison summary below was verified directly against `doi:10.1038/s41597-025-05654-w` (`PMC12297453`) and the Dryad source files; standalone intermediate comparison files are not redistributed in this deposit.
- No copy of the data descriptor in this deposit: the licence of the available copy (creativecommons.org/licenses/by-nc-nd/4.0/) does not allow redistribution; citation and short quotes only.
- Agrees (8): device.make (Shimadzu); device.model (FOIRE-3000); device.wavelengths_nm (780, 805, 830); device.sampling_rate_hz (14); placement.n_sources (16); placement.n_detectors (16); placement.digitized (yes); participants.n (72).
- Filled in from the data descriptor (1): EthicsApprovals = received approval from the local ethics committee (KEK-Bern, BASED-ID 2020-02978) in dataset_description.json (doi:10.1038/s41597-025-05654-w, Methods > Ethics statement, paragraph 10).
- Stated by the data descriptor, not in the BIDS metadata of this deposit (summarized here, not written into data or participant files) (6): placement.holder (cap arranged to leave room for the CI transmitter behind the ear); placement.regions (temporal, visual (occipital), prefrontal); device.short_separation (yes); device.n_short (3); placement.digitizer (Structure Sensor Pro 3D scanner on an iPad Pro (positions labelled in MeshLab)); participants.population (patients: cochlear implant users, normal-hearing controls).
- Disagrees (0): nothing.
- Ethics (data descriptor): "received approval from the local ethics committee (KEK-Bern, BASED-ID 2020-02978)" (doi:10.1038/s41597-025-05654-w, Methods > Ethics statement, paragraph 10); consent: "All participants provided written informed consent before their participation.".


## Overlap, identical recordings and missing values (checked 2026-11-28)
- Missing values: 60 of the 72 recordings contain NaN, in whole channels (every sample of the channel is NaN); up to 21% of the values of a recording. NaN values are kept as NaN (not replaced by zero, not interpolated). They are in the released files: the conversion compared every output with its source file (equal).

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`).
- `derivatives/fnirs-montage/`: 3D `fsaverage` optode and channel coordinates mapped from digitized source landmark frames (`T2`) where available (`11` montages across `12` recordings; `60` recordings have no usable digitized optode positions).
