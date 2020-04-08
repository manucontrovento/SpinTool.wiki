# Get Started

1. First start **Jackd** (i.e **QJackCtl**) and then SuperBoucle. Check in QJackCtl if SuperBoucle Main Output is connected with the soundcard (Playback). 

![SB jack connections](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_JackConnections.png)

2. To make it simple now make sure you have a bunch of Loops (wav, ogg,…) with the same length and the same bpm. 
3. Adjust the bpm of the song according to the bpm of the loops.

![SB Master BPM](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_Master_BPM.png)

4. Drag’n’drop your loops in the clip matrix. 
5. “Edit” the first clip and look at the black Info Box how many beats are in the loop. Adjust the “Beat Amount” to “Beat in Size” in the Info Box, or just try around with 4, 8, 16, 32…

![SB clip BPM](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_Clip_BPM.png)

6. Do the same for all clips. To keep it simple first put for all clips the same beat amount. 
7. Click on “Play” and trigger the clips with “Start/Stop” and let it groove!
8. If you have a Midi Controller (e.g. a launchpad) plug it and connect it via midi with SuperBoucle in both directions: SuperBoucle to Midi Controller and Midi Controller to SuperBoucle. Maybe you’ll need **a2jmidid** (a2jmidid -e) to bridge Alsa Midi to Jack Midi. 

![SB a2jmidid bridge](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_a2jmidid.png)

9. Go to the _menu → Device → Add Device_… Start mapping your device and put the color values. See the midi device configuration chapter for more information. Save your midi controller configuration file, open it in the Device Manager and activate it in the device list in the menu Device. 
10. Enjoy live performance!