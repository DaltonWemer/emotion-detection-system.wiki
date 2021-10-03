Audio Feature Extraction
US.6 T-02, T-03, T-04, T-05, T-06 
Subject: Audio Processing Documentation 
Wednesday, September 29th, 2021

# Introduction
Once an audio recording has been created through the recording process it is then preprocessed as outlined as outlined in the [Audio Processing](https://github.com/DaltonWemer/emotion-detection-system/wiki/Audio-Processing) section of the wiki. When that preprocessing is complete features are then extracted. This feature extraction is the main focus of this page.

# Features Extracted:
##Chroma Feature
The chroma feature is a descriptor, which represents the tonal content of a musical audio signal in a condensed form. Therefore chroma features can be considered as important prerequisite for high-level semantic analysis, like chord recognition or harmonic similarity estimation. A better quality of the extracted chroma feature enables much better results in these high-level tasks. Short Time Fourier Transforms and Constant Q Transforms are used for chroma feature extraction.

## Mel Frequency Cepstral (MFCs) and Mel Frequency Cepstral Coefficients (MFCCs)
MFCs are a representation of the short-term power spectrum of a sound, based on a linear cosine transform of a log power spectrum on a nonlinear mel scale of frequency. Mel-frequency cepstral coefficients (MFCCs) are coefficients that collectively make up an MFC. The MFCCs of a signal are a small set of features (usually about 10-20) which concisely describe the overall shape of a spectral envelope. In sound information retrieval, it is often used to describe timbre.

## Spectral Contrast Feature
Spectral Contrast deals with the strength of spectral peaks, valleys, and their difference separately in each sub-band, and represents the relative spectral characteristics. Octave-based Spectral Contrast feature has a better discrimination among different speakers than MFCC.

## Tonnetz Feature
In musical tuning and harmony, the Tonnetz (German: tone-network) is a conceptual lattice diagram representing tonal space first described by Leonhard Euler in 1739.Various visual representations of the Tonnetz can be used to show traditional harmonic relationships in European classical music. These are useful for identifying tonal harmonies and disharmonies in speech.

# Extraction of Features
In `emotion-detection-system\external_programs\utils.py` you will find the feature extraction method `extract_features`. This function accepts two arguments:

1. A path to the .wav file to be classified
2. A list of the feature types and whether they should be extracted

Extracted features are then returned as a Numpy hstack (horizontally stacked sequence of arrays).

# References: 
### Chroma feature: https://en.wikipedia.org/wiki/Chroma_feature
### MFCCs: https://en.wikipedia.org/wiki/Mel-frequency_cepstrum
### Spectral Contrast: https://www.ese.wustl.edu/~nehorai/paper/specom03.pdf
### Tonnetz: https://en.wikipedia.org/wiki/Tonnetz
### Librosa feature extraction documentation: https://librosa.org/doc/main/feature.html