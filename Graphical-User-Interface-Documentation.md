# Using The GUI

![GUI](https://i.imgur.com/y5QoPpQ.png)

1. Press 'Record' Button

>   This will start the application recording. An animation will appear and sound will play indicating that recording has started. At any point pressing >the record button again will end the recording. Additionally the recording process will stop itself after 10 seconds. Emotion classification will >immediately begin once the recording has stopped.

2. Press __INTERACT WITH PROGRAM__ button

   this will send a message named "hello" from js to python
   and python will read it and print a message

3. Press __TERMINATE PROGRAM__ button

   a termination message ("terminate") is sent to the program which knows
   to stop the loop and execution

4. Press __HOW TO OPEN A FILE__ button

   from ```electron/gui_example.js``` an ipc.send message is sent to the main.js
   which will then read and output `config.json` values (fast feature to store settings).