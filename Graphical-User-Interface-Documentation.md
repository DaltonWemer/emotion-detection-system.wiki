# Using The GUI


![GUI](https://lh5.googleusercontent.com/obZNY7sJDA9pw6yyhIdXZpC5krxHPr6gsnhVeQND5ZSBaRBY6g-4rbG-WL4x_rbsMjqfLuxWb3p-xhtCeAAC=w2559-h1329-rw)


// this all needs to be changed

1. Press __LAUNCH PROGRAM___ button

   this will launch a python application with a loop inside,
   that is waiting for data to be send from js

2. Press __INTERACT WITH PROGRAM__ button

   this will send a message named "hello" from js to python
   and python will read it and print a message

3. Press __TERMINATE PROGRAM__ button

   a termination message ("terminate") is sent to the program which knows
   to stop the loop and execution

4. Press __HOW TO OPEN A FILE__ button

   from ```electron/gui_example.js``` an ipc.send message is sent to the main.js
   which will then read and output `config.json` values (fast feature to store settings).