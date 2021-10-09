# Training the Classification Model

It is already trained, you can run `external_programs\classify.py` to classify a .wav file stored in: `emotion_detection_system/recordings/recording.wav`. Note that this command must be ran from the root of the project in order to avoid path issues.

You can:
- Tweak the model parameters ( or the whole model ) in `train.py`.
- Add more data to `data` folder in condition that the audio samples have a sample rate of 44100 hz. This data folder path is stored in a variable at the top of utils.py
- Edit the emotions specified in `utils.py` in `AVAILABLE_EMOTIONS` constant.

When you modified anything, you can train the model with new data / new parameters by running `python ser.py` from within the `emotion-detection-system\external_programs` directory.