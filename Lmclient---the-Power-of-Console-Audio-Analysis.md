Check [source code](https://github.com/vmkononenko/music-dsp/tree/dev/client) and you'll find a `client/` folder containing a pretty versatile tool for audio analysis with `libmusic-dsp`. It's also an easy way to debug new library functionality.

Compile the project with `-DWITH_CLIENT=1` and you'll get `lmclient` in the `bin/` dir (refer to [Setting Up Development Environment](https://github.com/vmkononenko/music-dsp/wiki/Setting-Up-Development-Environment) on how to build the project).

Check some of its nifty features below.

## Pitch Class Profile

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
Here you go! We chose a test sound with only one chord played, used `--pcp` for PCP output and `-n 1` to print PCP for only one window. The lib has done its math and found corresponding amplitudes for all notes.

## Limitations