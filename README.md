[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001135-blue)](https://doi.org/10.82901/nemar.nm001135)

# Virtual T-maze paradigm including resting EEG: Example dataset

This raw EEG dataset contains all 34 continuous BrainVision recordings from the virtual T-maze example study by Johannes Rodrigues and Johannes Hewig. Each recording includes resting EEG and task training followed by the virtual T-maze. Some also include ratings after the task. The recordings were collected for a student project and used to demonstrate the EPOS processing pipeline.

## Source

- Dataset record: https://zenodo.org/records/4697026
- DOI: https://doi.org/10.5281/zenodo.4697026
- Version: the record has no version number, so `SourceDatasets` gives its publication date, 2021-04-16.

The data availability statement in [EPOS: EEG Processing Open-Source Scripts](https://doi.org/10.3389/fnins.2021.660449) points to this record. Table 2 lists the same 34 participants. The data here precede the paper’s processing steps.

## Participants and recordings

Each of the 34 participants contributed one recording. The recordings span 42.28 hours, ranging from 37.1 to 89.4 minutes each. The 34 unique file stems in the record correspond to the participants in Table 2. The source provides no demographics, so `participants.tsv` contains only `participant_id`.

Hours were computed from the size of each .eeg file (bytes divided by 66 channels, 2 bytes per sample and 250 samples per second) and agree with the durations that the BrainVision reader of MNE-Python reports for the headers.

## File layout

Each participant directory contains a scan table and an `eeg` folder. The folder holds one signal file, one header and one marker file, plus the recording metadata, channel table and event table. Across the 34 folders there are 68 BrainVision text files (34 headers and 34 marker files) and 34 binary EEG files. The shared event definitions and participant table are at the dataset root.

## Task label

There is one task label, `virtualtmaze` (`TaskName` "Virtual T-maze"). Each recording is a single continuous file that, according to the record, holds 8 minutes of resting EEG, training sessions before the virtual T-maze task, the virtual T-maze task and partly the rating sessions after it. The record does not split these parts into separate files and its marker documentation does not name the training or rating sessions, so they could not be separated into task or run labels. In every recording the resting EEG markers appear four times with eyes closed (code 253) and four times with eyes open (code 254). There are no session or run labels.

## Events

`events.tsv` lists every stimulus marker of the original marker file: 6496 markers in total, of which 272 are resting markers (codes 253 and 254), 3325 are cue markers and 2899 are feedback markers of the task. The first marker of each original marker file is a New Segment marker that holds the recording start, which is not an event and is not listed. The column `value` holds the marker code as recorded (the marker "S 41" is code 41), `trial_type` holds the name that the record's file Information_about_markers.txt gives for that code, `marker_group` holds the heading under which that file lists the code (Resting, Cue marker or Feedback), and `sample` is the position in data points counted from 0. Markers have size 1 data point, so every duration is 0. Every code present in the data is documented in that file; the codes S45, S47, S50 and S51 are documented there but do not occur in any recording. `task-virtualtmaze_events.json` describes the columns and lists each code with the record's wording. Information_about_markers.txt itself is not deposited, because it is a documentation file and not a recording.

## Recordings and headers

Each recording has 66 channels at 250 Hz (sampling interval 4000 microseconds), stored by BrainVision Recorder with a Brain Products BrainAmp amplifier as 16-bit integers in the BrainVision multiplexed binary format. The channels are the same in every recording. Sixty-four are EEG electrodes (names from the 10-10 system such as Fp1, Fz, FCz, Iz, PO9 and O10, as listed in channels.tsv), the 65th is called `sc` and the 66th is called `Heart`. The `Heart` channel is typed ECG because its name is `Heart` and the amplifier setup in the headers that have one lists heart electrodes (Heart+ and Heart-). The `sc` channel is typed MISC: its channel line gives a resolution of 152.6 microvolts per bit (0.1 for all other channels) and, in the headers that have an amplifier setup, DC coupling, and the record does not say what it measures. All channels are listed in microvolts in the headers.

The headers list these filter settings. The amplifier setup lists, for the EEG and Heart channels, a high-pass filter with a time constant of 10 seconds and a low-pass cutoff of 1000 Hz, and for `sc` DC coupling and 1000 Hz; the notch filter is Off for all channels. For 27 recordings the recording software's filters are listed as Disabled. For one recording the software filters section lists a 0.3 second high-pass time constant and a 70 Hz low-pass for channels 1 to 64 and 66, and Off for channel 65. Six recordings have an empty comment section, so their filter settings are not stated and are given as n/a in their sidecars. The record and the headers do not name the reference electrode or the ground electrode, and they do not state the mains frequency, so `EEGReference`, `EEGGround` and `PowerLineFrequency` are n/a.

## Conversion and privacy

The source contains 34 BrainVision file sets and one marker guide. Each file set includes the signal (.eeg), header (.vhdr) and marker (.vmrk) files. All three are included for every participant under BIDS names. The .eeg files match the source checksums. File references in the headers and markers use the new names. New Segment markers retain their positions without dates or times. The 28 headers with impedance tables retain the measurements without the measurement clock times. The scan tables list file names only.

## Quality control

The light NeuralReport check loaded all 34 recordings at 250 Hz. The [report](derivatives/neuralreport/report.html) includes a sample of timelines. Its event counts refer to that sample. The event totals above come from all 34 marker files.

## Ethics

The record states: "The protocol was approved with the file reference GZEK-2017-18 by the local ethics committee of the department of psychology of the Julius-Maximilians-University of Würzburg (Ethikkommission des Institutes für Psychologie der Humanwissenschaftlichen Fakultät der Julius-Maximilians-Universität Würzburg)." The record also states, in the sentence before it: "All subjects gave written informed consent in accordance with the Declaration of Helsinki before they participated in the experiment." The ethics statement quoted in `EthicsApprovals` is taken from the record's own description text on Zenodo.

## Related publications listed by the record

- Rodrigues, J. (2016). Let me change your mind... Frontal brain activity in a virtual T-maze. https://opus.bibliothek.uni-wuerzburg.de/frontdoor/index/index/docId/14328
- Rodrigues, J., Allen, J. J. B., Müller, M., & Hewig, J. (2021). Methods matter: An examination of factors that moderate predictions of the capability model concerning the relationship of frontal asymmetry to trait measures. Biological Psychology, 158, 107993. https://doi.org/10.1016/j.biopsycho.2020.107993
- Rodrigues, J., Müller, M., & Hewig, J. (2020). Cardiac defensive reactions and orienting responses correspond to virtual withdrawal behavior choices in a virtual T-maze. International Journal of Psychophysiology, 158, 73-85. https://doi.org/10.1016/j.ijpsycho.2020.08.010
- Rodrigues, J., Müller, M., Mühlberger, A., & Hewig, J. (2018). Mind the movement: Frontal asymmetry stands for behavioral motivation, bilateral frontal activation for behavior. Psychophysiology, 55(1), e12908. https://doi.org/10.1111/psyp.12908
- Rodrigues, J., Ziebell, P., Müller, M., & Hewig, J. (2020). Tell me what I told you Mini-Me: Constructing and providing a two layer feedforward networks for behavioral classification of continuous data. https://doi.org/10.23668/psycharchives.4199

## Licence

The licence is CC-BY-4.0, as stated by the Zenodo record and its DataCite metadata. The full licence text is in the `LICENSE` file. Please cite the record and the EPOS paper as given in `HowToAcknowledge` in dataset_description.json.
