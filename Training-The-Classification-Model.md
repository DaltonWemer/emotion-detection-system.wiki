# Training the Classification Model

It is already trained, you can use `classify.py` classify a .wav file stored in: `emotion_detection_system/recordings/recording.wav`

You can:
- Tweak the model parameters ( or the whole model ) in `ser.py`.
- Add more data to `data` folder in condition that the audio samples have a sample rate of 44100 hz
- Editing the emotions specified in `utils.py` in `AVAILABLE_EMOTIONS` constant.

When you modified anything, you can run `ser.py` to retrain the model.