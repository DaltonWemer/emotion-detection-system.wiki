# Recording Archive 
***
All short voice commands recorded by the user via the Electron front-end will be archived in the program files. The corresponding raw version and the processed version for each short voice command are archived in the respective folders located in `emotion-detection-system/records/archive/processed` and `emotion-detection-system/records/archive/raw`. They are named according to the time and date when the recording was initialized, which means corresponding raw and processed archives will contain the same timestamp in the filename. 

# Classification Logging
***
In addition to each recording having a processed and raw archive, there will also be log files containing statistics about the audio files and classification results located in `emotion-detection-system/records/archive/result_logs/`. The log files will contain the same timestamp in the filename as their corresponding raw and processed recordings. The log files will contain the following Statistics:
* Classification date and time
* Classification result
* Time to process
* Raw recording path
* Processed recording path
* Raw recording length
* Processed recording length
* Classifier alpha value
* Classifier batch size
* Hidden layer sizes
* Learning rate
* Max iterations

# Error Logging
***
In the case that an error occurs, the user will be notified in the result field in the GUI. Error details will be logged in `emotion-detection-system/records/errors.log`. For any and all errors that occur, the time and date of the error and the exception associated with the error will be logged in `errors.log`. 
