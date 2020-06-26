### Macros
A macro is a sequence of actions that are being played. A macro can consist of multiple actions.

### Actions
An action is a part of a macro. It is responsible for a partial thing to happen. Like a key being pressed or a sound being played.
Actions are executed in order from top to bottom. If you "Await execution of this action" is ticked, the next action is being played when the current one is done playing, otherwise, it will continue to the next action without waiting for the previous to finish.

### What the purpose of ...

#### Play a sound
This action will playback a sound file. You can finetune the volume for that specific file, set in and out marks as well as the output device (this comes in handy when doing soundboard check [VoiceMeeter & Lunchpad](https://github.com/ruohki/lunchpad/wiki/VoiceMeeter-&-Lunchpad)

![PlaySound Action](https://i.gyazo.com/7e685454e3d6f8765b848f94c9fe5e65.png)

***

### Text to speech
Text to speech, in short TTS, allows you to have your pc read a line of text to you with. The voices that are available are derived from the operating system.
Sadly it is not directly possible to read back a text on a target audio device.

![TTS Action](https://i.gyazo.com/3792d4be13713d562252f3ca463bb0ec.png)

***

### Launch application
The launch application actions are very powerful and lets you extend the functionality of Lunchpad almost endlessly. From launching simple applications you can also launch scripts written in any language for example python.

- "Wait until application is closed / finished" will try to wait for an application or script to close before continuing, useful for scripts.
- "Windowless if possible" tries to hide the application window, also useful for running scripts
- "Kill when macro gets stopped" will kill the launched process if you use a "Stop all macros" action

Here is an example on how to run a nodejs script (if node js is installed properly)

![Launch App](https://i.gyazo.com/81dc499e13c601dd0ed89ae511693b61.png)

***

### Hotkey sequence

### Switch active page

### Flip flop

### Push to talk

### Set button color

### Delay

### Stop ALL macros

### Stop this macro

### Restart this macro
