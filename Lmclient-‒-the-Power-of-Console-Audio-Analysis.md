Check [source code](https://github.com/vmkononenko/music-dsp/tree/dev/client) and you'll find a `client/` folder containing a pretty versatile tool for audio analysis with `libmusic-dsp`. It's also an easy way to debug new library functionality.

Compile the project with `-DWITH_CLIENT=1` and you'll get `lmclient` in the `bin/` dir (refer to [Setting Up Development Environment](https://github.com/vmkononenko/music-dsp/wiki/Setting-Up-Development-Environment) on how to build the project).

Check some of its nifty features below.

## PCP - Pitch Class Profile

Why start with the boring ones? Let's play the trump card and watch Pitch Class Profile of the audio piece right from terminal!
```
% bin/lmclient --pcp -n 1 ../music-dsp/tests/test_sounds/chords_separate/C_chord_construction_guitarlessonworld.wav
                                                  |                     
                                      |           |                     
                                      |           |        |            
                                      |           |        |            
                                      |           |        |            
                                      |           |        |            
                                      |           |        |            
                                      |           |     |  |            
                                      |           |     |  |            
  |                                   |     |     |     |  |            
  C C#  D D#  E  F F#  G G#  A A#  B  C C#  D D#  E  F F#  G G#  A A#  B
```
Here you go! We chose a test sound with only one chord played, used `--pcp` for PCP output and `-n 1` to print PCP for only one window. The lib has done its math and found corresponding amplitudes for all notes. What that means? Look for the answer in the next section.

Play with `-w` to see how window size affects results.

Check studies below to find more information on the PCP term and understand why it's built of 24 notes instead of 12.

### Studies
1. Takuya Fujishima - Realtime Chord Recognition of Musical Sound: A System Using Common Lisp Music<br>
1. Matthias Mauch, Simon Dixon - Simultaneous Estimation of Chords and Musical Context From Audio

## Find played chords
Now it's time to know which chord does that PCP from the previous section correspond to.
```
% bin/lmclient -c ../music-dsp/tests/test_sounds/chords_separate/C_chord_construction_guitarlessonworld.wav 
  0:  ?? [0, 0.09]
  1:   C [0.09, 2.38]
```
The library has detected chord see in the time interval from 0.09 to 2.38 seconds.

Play with `-w` to see how window size affects results.

### Caveat
In current version `-c` option benefits from HMM-based library chord detection mechanism. That means that chord detection is performed not on per PCP basis, but it takes into account all sequence.

In order to find which chord that PCP corresponds to, the above used command has to be change to the following:
```
bin/lmclient -c -n 1 --legacy ../music-dsp/tests/test_sounds/chords_separate/C_chord_construction_guitarlessonworld.wav
```

## Limitations