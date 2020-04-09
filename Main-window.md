# Main Window

This is the main window of SuperBoucle

![SB main window](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_Main_window.png)

**MENU**: File (Create, Open & Save Songs, Quit SuperBoucle), Device (Manage Midi-Devices), View (Fullscreen, Show Playlist Editor, Show Port Manager, Preferences).

**SONG PROPERTIES**: Properties of the song.

**CLIP PROPERTIES**: Properties of the selected clip (“Edit”).

**CLIP MATRIX**: All the loops of the song in a matrix view.



***

## Song Properties

![SB song properties](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_song_details.png)

**MASTER VOLUME**: Master volume (active for all ports). This will turn down or up the volume of all ports (0-100).

**TRANSPORT**: Time and Beats/Samples, derived from Jack transport. It also shows a "rec" red label when SuperBoucle is in recording mode.

**TRANSPORT BUTTONS**: Rewind (go to 0), Play, Pause, Record, Go To Position.

**GO TO POSITION**: Select the beat you want to reach while clicking the Go To Position Button.

**BPM**: Beat per Minutes (the timing of the song).  Set up the BPM of the Song (depending of the BPM of the loops). Ideally, use only loops with the same BPM amount. 

**BEAT PER BAR**: Set up how many beats are in one bar (depending of the loops as well).


***

## Clip details

![SB clip details](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_clip_details.png)

This Clip Details Panel is shown when selecting a clip (usually when you click on “Edit” on the clip you want to edit, but you could also activate an option to see clip details when it's triggered by MIDI device).

**CLIP NAME**: Name of the clip. At first it's the name of the file in the selected clip, but you can rename it if you need to.

**INFO BOX**: It shows size in sample and size in beat of the selected clip, and the file name too.

**BEAT AMOUNT**: How many beats are in your clip? If you are not sure have a look to the black INFO BOX.

**CLIP OFFSET SAMPLE**: It gives a sample offset to your loop (move it forward or backward in the time). This is usually used for fine tuning.

**CLIP OFFSET BEAT**: Same as with samples but with beats. 1.0 will offset the loop to one beat, 0.5 to half a beat etc.

**OUTPUT PORT**: Use Main if you want this clip to play from main stereo output. If you need dedicated outputs for mixing afterward, or for other use (metronome, aux, etc) then select here in which port you want to route your selected clip. You can create new ports here or in the Port Manager. Then port routing has to be managed in Jack settings. All the Ports in SuperBoucle are stereo (L, R).

**MUTE GROUP**: Assign mute groups. All clips in a Mute Group will be linked, so triggering one clip will mute the others in the group. Very handy if you have many bass lines, put them in the same mute group (e.g. 1) and just swap them easily, by triggering one of them the others will mute automatically! (0 = No Mute Group)

**ONE-SHOT CLIP**: If you select one-shot, this clip will not be looped and therefore it will play once. To make it play again, start the clip again or launch a scene which includes this clip. Useful also for songs final bar.
 
**VOLUME**: Volume of the selected clip (0-100).


**REVERT**: To reverse the loop.

**EXPORT SAMPLE**: To save the loop as .wav file.

**NORMALIZE**: To normalize the loop (maximum amplitude of volume).

**DELETE CLIP**: Remove the clip from the song.


***

## Clips

![SB clips](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_clips.png)

**ADD CLIP**: To open the “Add Clip Dialog”. Ctrl+left click will open the file search dialog straight away. You can also add clips via Drag’n’Drop (just drop your loops in the wanted clips).

**PLAY/STOP**: Trigger the clip to Start/Stop.

**EDIT**: To show (ad edit) in the left panel the Clip Properties.


### Colors

By default, these are the colors of the clips (on screen and on controller buttons both)

CLIP IS **RED**: Clip is not playing. **RED BLINKING**: Clip is playing and is triggered to stop.

CLIP IS **GREEN**: Clip is playing. **GREEN BLINKING**: Clip is stopped and is triggered to play.

CLIP IS **AMBER**: Clip is recording. **AMBER BLINKING**: Clip is triggered to record.


_From Preference windows anyway you could switch to another setting, which has **AMBER** for clips not playing and **RED** for recording clips (as you see in there images)._


***

## Add clip

![SB  add clip]( https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_add_clip.png)

**LOAD NEW FILE**: To open the file search dialog.

**USE FILE**: To use an already imported or recorded loop.

**EMPTY CLIP**: To create an empty clip for recording.


Switch "One-shot clip" if you already want to use this clip one-shot.

New clips are by default created with the same beat amount of the song.