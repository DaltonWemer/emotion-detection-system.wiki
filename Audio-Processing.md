US.6
T-01, T-07
Subject: Audio Processing Documentation
Wednesday, September 29th, 2021

# Introduction
The quality of the recorded audio commands, especially the training dataset, will have a direct effect on
the accuracy of the classification system. The presence of non-speech data in the recordings (i.e., noise)
can make it harder for the model to classify the emotion of the user. This is because noise carries no
valuable information that can be used to infer the emotion of the user. Thus, a processing stage is included
in our system to omit unnecessary data in the user recordings before classification.
The figure below is a high-level, generic diagram of how audio data and classification data are passed
between different components of the EDR system. This documentation will focus solely on the audio
processing component, which is highlighted in green.

![Audio Processing Flow Chart](https://i.imgur.com/zqZV4WM.jpg)

# Extraction of Features
In `emotion-detection-system\external_programs\utils.py` you will find several preprocessing methods.

### highPassFilterStage
Uses scipy's butterworth filter to highpass frequencies

### denoiseStage
Uses denoise library to denoise the signal

### trimStage
Uses librosa to cut off silent sections before and after the voice command

### processPreloadedAudio
This method is responsible for consecutively calling the three methods listed above

# Audio Submission
The audio processing unit can accept the path to a .wav file (the .wav file must have a sample rate of
44,100hz with 16-bit PCM encoding) or floating-point time series of an audio signal, which is held in an
array that is generated from a .wav file using Librosa's load function. Regardless of the submission
method used, the audio processing procedures are still the same. Note that the processing component
only accepts .wav files with a sample rate of 44,100hz. An exception will be thrown if the sample
rate is not 44,100hz.
To submit a .wav file, the processAudio(filename) function is used, with the only argument being the path
to the .wav file (e.g., processAudio("C:\Users\Brendan Beck\Desktop\test_input.wav").
If you have already extracted a floating-point time series of a .wav file using Librosa's load function, you
can process this signal using processPreloadedAudio(inputSignal, inputSignalSampleRate). The
inputSignal parameter is the signal array and the inputSignalSampleRate accepts an integer represented
the sample rate of the input signal. Librosa's load function should return both of these values to you. The
code snippet below provides an example of how this function should be used.
inputSignal, inputSignalSampleRate = librosa.load(filename, sr=None)
processPreloadedAudio(inputSignal, inputSignalSampleRate)

# Processing Stage
There are three main audio effects applied to the input audio in the following order: A highpass filter, a
denoiser, and a trimmer. When processAudio and processPreloadedAudio are invoked, the input audio is
routed through these effects, and a new array containing a floating-point time series of the processed
signal is returned.

# Highpass Filter Stage
The highpass filter, implemented inside of the highPassFilterStage() function, attenuates sounds below a
certain frequency cutoff. Typically, the lowest frequency range a human's voice will reach is around 100 -
120 Hz. Sounds occurring at frequencies lower than 100 Hz will not be valuable to the classification
system; By mitigating these inaudible low frequencies, we can improve the accuracy of the classification
system. The highpass filter implemented uses a 6th order Butterworth highpass filter with a default 120
Hz cutoff frequency, which implies an 18db roll-off per octave. This means that some frequencies below
120 Hz pass, but the attenuation increases as you approach 0 Hz.
The highPassFilterStage(inputSignal, inputSignalSampleRate, cutoff) function accepts three arguments:
The input signal, the sample rate of the input signal, and the cutoff frequency. The input signal and input
signal sample rate arguments are identical to the datatypes used in processAudio(). The cutoff argument
will change the frequency at which the cutoff will begin; It is highly recommended that this value is kept
at 120 Hz for both male and female voices. This function will return an array containing a floating-point
time series of the filtered signal.

# Denoising Stage
The denoising stage utilizes the noisereduce Python library which can be found at
https://github.com/timsainb/noisereduce. This noise reduction algorithm is non-stationary and calculates
the noise profile automatically in intervals; Using this method, we do not have to provide a signal
containing a noise profile. The noisereduce functions perform spectral gating on the signal, which can
emphasize the user's speech from background noise, thus increasing classification accuracy.
The denoising stage is implemented in the denoiseStage(signal, sampleRate) function. The input signal
and input signal sample rate arguments are identical to the datatypes used in processAudio(). After
denoising is complete, the function will return an array containing a floating-point time series of the
denoised signal.

# Trimming Stage
The trimming stage is the last audio effect to occur in the chain. This effect improves classification by
eliminating redundant and silent sections of the signal before and after the command; This also improves
memory usage and classification times as the audio recordings are cut shorter.
Trimming is implemented using Librosa's trim function, which uses a standard noise gate methodology. A
threshold value in decibels is established relative to the maximum amplitude of the input signal. Indexing
from the beginning of the input signal, the moment the input signal's amplitude equals this threshold
value, the start index of the trimmed signal is established. This process is repeated again; however, the
signal is indexed in reverse to find the ending index of the trimmed signal.
The trimStage(signal, samplePad = 10000, threshold = 25) function accepts three parameters: An array
containing a floating-point time series of the input signal, the number of samples that will pad the
beginning and end of the trimmed signal, and the threshold in decibels that will trigger the start and end
trimming. This function will return a new array containing the floating-point time series of the trimmed
signal.

It is highly recommended that the samplePad argument is kept at 10,000 to prevent the trimming stage
from slightly cutting off the beginning of spoken phrases.
If the recorded audio is done in a loud environment that results in a very low signal-to-noise ratio, there
will be little, if at all, sections trimmed before and after the spoken command. The team has found that a
25db (below maximum amplitude) threshold works virtually all situations where a decent signal-to-noise
ratio is achieved. Increasing the threshold value will allow more sound to pass above the threshold, which
will decrease the effectiveness of the trimming. Decreasing the threshold value below 20db is not
recommended, as you risk trimming parts of the voice command.