US.3
T-03, T-04, T-05, T-06
Subject: Dataset
Saturday, September 25th, 2021

# Introduction

Due to research policy and limited time, team five is limited to using internal datasets for training and
testing the emotional detection and recognition (EDR) system. For the first sprint, we have created a
dataset in which each team member recorded fifty commands in five different emotions: normal, happy,
angry, sad, and fearful. As a result, we have 1,500 audio samples that can be used for testing and training.
We may repeat this process again to better train the model and yield a higher classification accuracy,
meaning we would have 3,000 audio samples.

# Directory and Dataset Organization

The dataset is being hosted on Google Drive, and it can be accessed through the following URL:
https://drive.google.com/drive/folders/14kRNkbuo_Ky7kZ0emC6I59-kNrrGvzof?usp=sharing
All of the samples have been organized into folders that correspond to all six team members. Each sample
follows a strict naming convention such that it can be easily parsed for automated training in Python. The
naming convention is <command number>-<emotion>-<member name>. The command number signifies
what command has been spoken in the sample. It is numeric and corresponds to the list of commands
given at the end of the SRS document; This list has been appended to this document for convenience. The
emotion field signifies what emotion the team member expressed when recording the command. The
emotion can only be one of the following options: normal, happy, angry, sad, or fearful. Lastly, the
member name is the team member credit for creating the sample. An example of a properly named sample
in the dataset is "1-brendan-happy.wav".

# Recording and File Format Specifications

To yield the best accuracy, the team has followed strict guidelines for creating samples. All of the samples
in the dataset have been recorded with the CMTeck USB Computer Microphone in a quiet environment.
While recording, each team member has ensured that they are within 2ft of the microphone. Each sample
recorded must be free of distortion (i.e., the recording exceeds 0 dB at any given time. Each team member
must be cautious of plosives (e.g., loud transients that occur when the recorder's breath impacts the
microphone) and inauthentic expressions of emotions.
Each team member used Audacity to record and export the samples. Using Audacity is not a strict
requirement; however, the recorder must ensure that the sample is exported as a ".wav" file with the
following settings: mono channel, 44100 Hz sample rate, 32-bit float dynamic range, and signed 16-bit
PCM encoding during export.

# Command List for the Dataset

Below is a list of fifty commands from the SRS document that are used for recording the dataset. The
numbers associated with each command corresponds to the filenames in the dataset. No commands have
or will be recorded that are not listed in the table below.

Voice commands
1. Go home
2. How’s the weather tomorrow?
3. Dial 911
4. Is it cold today?
5. Call Mom
6. Cancel the 2pm alarm
7. Spell banana
8. Turn the volume down
9. Call Police
10. Set temperature to 75
11. Play music
12. What’s the best operating system?
13. Cancel alarm
14. Set an alarm for 8am
15. Show camera
16. Cancel all the alarms today
17. Make coffee
18. What is my flash briefing
19. Lock doors
20. Why are you so annoying?
21. Make it warmer
22. Remind me to do laundry.
23. Play the news
24. When is my son’s birthday?
25. Read my calendar
26. What do you think of Siri?
27. I am sad
28. How’s traffic today in Springfield?
29. Turn on light
30. I am not happy today
31. Turn off fan
32. What is on my calendar today?
33. Change your voice
34. Are you afraid of the dark
35. Who are you?
36. What is the value of PI?
37. Lower the temperature
38. What is zero divided by zero
39. Set 10 minutes timer
40. Is it going to snow today?
41. Tell a joke
42. How will the weather be at night?
43. Sing me a song
44. Who’s the president of USA now?
45. Tell me a story
46. What’s the Italian of “Good morning”?
47. Read me a haiku
48. How’s the weather of Bangladesh now?
49. What’s the weather today?
50. Do not answer to my kid