# Emotion Detection and Recognition System

### Welcome To Our Wiki! 

Specific documentation for each aspect of the application can be found via the links in the sidebar to the right.

This project contains a simple electron GUI that allows the user to record .wav files. After they are recorded the emotion in them is classified. The Electron shell contains all the interface and recording features. When the Electron shell finishes recording, it immediately calls a Python script against the .wav file. This Python scripts extracts features from the audio then classifies the emotion using an artificial neural net.

```text
electron
-------->|---------------|   executes 
         |   electron    |-------------> |-------------------|
         | html, css, js |               | python program    |
         |   --------    | >|.wav file|> | --------------    |
         |  > records    |               |  extracts         |
         |  > calls      |               |  features and     |
         |    python     |   emotion     |  classifies       |
         |    script     | <------------ |  emotion          |
         |---------------|               |-------------------|
```

