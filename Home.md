Welcome to the audio_emotion_analysis wiki!

This repo contains all the research work pertaining to the [ECE496 Speech Sentiment Analysis Project](https://github.com/capstone496/SpeechSentiments).

There are jupyter notebooks documenting my experimentations and a few utility tools.

# Utility Tools
## Voiced segment extractor: voiced_segment_extractor.py
This is a python command line tool that extracts voiced segments from audio files, as there can be unwanted silence periods in the file. The tool allows you to extract from a single file or a folder with all the audio files (the folder will be searched recursively for files) and output the results to a different folder (e.g. `./processed/`).

### Dependency
* webrtcvad: this is needed for voice activity detection. You can download this with `pip install webrtcvad`.

### Usage
Run `python voiced_segment_extractor.py -h` for instructions. 