### Play audio through microphone
This guide will show you how to play audio into a microphone using Launchpad and Virtual Audio Cable.<br/>
VAC creates a simple input/output device combo, which allows mixing audio played from Launchpad with your microphone.

## Step 1 - Install Virtual Audio Cable
Firstly, you'll need to install VAC which creates one virtual playback device, and one virtual recording device in your PC.<br/>
Download link can be found [here](https://www.vb-audio.com/Cable/index.htm).<br/>
![Download button](https://i.imgur.com/jMX91kD.png)

Just follow the installation instructions, and you should end up with two new devices in your "Sound" control panel.

## Step 2 - Mix microphone input with Launchpad input
Once VAC is installed, you should see a new playback and recording device.
What we're looking to achieve is the following:
![Graph](https://i.imgur.com/hOa4ppK.png)

To push your microphone audio into the CABLE Input, do the following:
1. Go to properties of your microphone<br/>
![Mic config 1](https://i.imgur.com/yvyNn3U.png)
2. Tick the "Listen to this device" tickbox and select the "CABLE Input" as the playback device, then click "OK"<br/>
![Mic config 2](https://i.imgur.com/mfG9sej.png)
3. Set the "CABLE Output" device as your default communications device<br/>
![Mic config 3](https://i.imgur.com/ZGUpw89.png)


## Step 3 - Configure new Launchpad buttons
You can now add new buttons onto your Launchpad.
When choosing your Sound Output in Launchpad, select "Cable Input" as per screenshot below.<br/>
![Launchpad config 1](https://i.imgur.com/WVArWaD.png)<br/>
If you also want to hear the sound in your speakers/headphones, create a second "Play a sound" action with the same sound, and set your headphones as the Sound Output.<br/>
Make sure that the "Await execution of this action" is set to off, to make sure the sound plays simultaneously on your speakers/headphones, and into the microphone output.<br/>
![Launchpad config 2](https://i.imgur.com/vDvym1b.png)


