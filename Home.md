![SuperBoucle](https://github.com/manucontrovento/superboucle/blob/master/superboucle/icons/logo.png)
_Open source live performance tool_

Welcome to the SuperBoucle wiki!
Work in progress...

***

# SuperBoucle

SuperBoucle is a loop based software fully controllable with any midi device, synced with Jack transport. You can use it on live performance or for composition.
SuperBoucle is composed of a matrix of samples controllable on screen or with external midi devices. SuperBoucle will send back information to the midi device, lighting up the buttons. Samples will always be synchronized, starting and stopping on a beat or group of beats. You can adjust the duration of sample (loop period) in beat and offset in beat. But you can also adjust sample offset in raw frame count negative or positive. Which mean that the sample can start before next beat (useful for reversed samples). You can also record loop of any size, adjust BPM, reverse, and normalize samples.

![SuperBoucle main window](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_Manual_01.png)

## Typical usage:
* You just need to control jack transport (play, pause, rewind) with external midi devices
* You have some instruments patterns but you have no idea of song structure
* You make live performances with pre-recorded instruments (you have no bass player for example) and you don’t want to have a predefined structure for the song (e.g. part 2 will be longer on some live performance...) 
* You want to perform all the arrangements on-the-fly on stage

## Main features
* Jack Transport Master (Start/Stop, BPM, etc.) 
* Recording (with auto record latency)
* Audio input / output (main and dedicated outputs via Port Manager) 
* Midi input / output
* Mute Groups
* Scene Manager (to pre-define and trigger specific parts of the song and groups of  clips)
* Playlist Editor (for a direct access to the songs during the performance)
* Drag’n’Drop samples from your File Manager into the grid of SuperBoucle 
* Normalize and revert samples 
* Negative sample offset, sample offset in beats or frames 
* It loads several formats: WAV, FLAC, AIFF, … (no MP3 support at the moment) 
* Full intuitive MIDI learn interface
* Support any MIDI device: generic keyboard, pad, BCF, Akai APC, … 
* Fully controllable by MIDI device or mouse/keyboard
* “Go to” function to move jack transport to a specified location

![SB learn function](https://github.com/manucontrovento/superboucle/blob/master/docs/img/SB_Manual_02.png)