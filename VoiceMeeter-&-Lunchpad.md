### Soundboard through microphone

This guide will teach you how to setup Lunchpad and VoiceMeeter so that you can play sounds through your microphone.
You will need a recent version of [Lunchpad](https://github.com/ruohki/lunchpad/releases) as well as [VoiceMeeter Banana](https://download.vb-audio.com/Download_CABLE/VoicemeeterProSetup.exe) and [Virtual Audio Cable](https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack43.zip).

1. Install everything, you might need to run the Virtual Cable setup as an administrator.
2. Reboot
3. Open your sound settings and setup like this:

#### Playback:

![Playback settings](https://i.gyazo.com/87eab0bcebba009007330c9fd2911050.png)

Set "VoiceMeeter **Aux** Input" as your default communication device
Set "VoiceMeeter Input" as your default device

#### Recording:

![Recording settings](https://i.gyazo.com/228cd0aaa22dd70699a966f57fbcbf64.png)

Set "VoiceMeeter Output" as your default device **AND** default communication device

4. Setup VoiceMeeter Banana

![VoiceMeeter Banana settings](https://i.gyazo.com/86ca09d9f687af3be0abf287dbb0a50a.png)

#### Section A
- Click on "Hardware Input 1" and choose your microphone device
- Click on "Hardware Input 2" and choose "CABLE Output (VB-Audio Virtual Cable)"
- Make sure that under "Hardware Input 1" only **B1** is turned on
- Make sure that under "Hardware Input 2" only **A1** and **B1** is turned on

#### Section B
- Make sure that on "VoiceMeeter VAIO" only A1 is turned on
- Make sure that on "VoiceMeeter AUX" only A1 is turned on

#### Section C
- Click on "A1" and choose your preferred audio output device

**Preffer ASIO over KS over WDM over MME**

5. Open Lunchpad and enter the settings page.
6. choose "CABLE Output (VB-Audio Virtual Cable)" as your Sound Output. 
7. Check "Push-To-Talk" and set a hotkey combo for that
8. When creating sound actions wrap those with a "Push-To-Talk" action

![Lunchpad Audio Macro](https://i.gyazo.com/08aa0b31f8ce47456ed408497aa92bb7.png)

9. Setup the push to talk the combination you choose in step 7 in the games you want to use it.

Final step: Have fun in games ~ each time you play a sound that has the push to talk action wrapping a sound action Lunchpad will press the actual key combo for you and play the audio straight through your microphone. The key combo won't be released before the last sound action has finished playing.
