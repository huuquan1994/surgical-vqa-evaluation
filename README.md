# When Does Detector Assistance Help Surgical Video Question Answering?

This repository accompanies a study of how detector evidence affects instrument identification
and action understanding in surgical video question answering. The videos show robotic training
exercises on porcine tissue.

## Dataset

The evaluation dataset is hosted on Hugging Face:
[quancap/surgical-vqa-evaluation](https://huggingface.co/datasets/quancap/surgical-vqa-evaluation).

- **117 clips** of 30 seconds from **94 source cases** in the
  [SurgVU dataset](https://github.com/isi-challenges/surgVU-dataset).
- **Main benchmark: 658 questions** in two groups. *Instrument identification* covers instrument
  naming (345) and actor identification (98). *Action understanding* covers action description
  (111) and action verification (104).
- **Matched-state set: 69 questions** on 24 of these clips. Each group asks the same questions
  about one instrument when it is absent, present without tissue interaction, and active.
- Each question has a reference answer and the scoring contract used for grading.
- Each clip provides the 30 input frames given to the models, with on-screen overlays masked.

![Six benchmark questions with one frame from each clip and the reference answer](docs/images/examples.jpg)

Each question refers to a whole 30-second clip; one of its 30 input frames is shown. The top row
shows instrument naming, action description and actor identification where the instruments act.
The bottom row shows harder cases: an instrument that is present but does not complete the
action, an instrument that is absent, and instruments that do not touch tissue. The middle
column asks the same question about two clips. The matched-state set pairs such questions
systematically across clips where the instrument is absent, present without interaction, and
active, so a correct answer must establish presence and action rather than describe an
instrument's usual use.

## Code

Implementation code will be released in this repository.

## License

The dataset and the example figure are available under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Frames are adapted from
the [SurgVU dataset](https://github.com/isi-challenges/surgVU-dataset) by Intuitive Surgical,
Inc. (CC BY-NC-SA 4.0); the figure crops them at the bottom for display. See the dataset card for
attribution and citation details.
