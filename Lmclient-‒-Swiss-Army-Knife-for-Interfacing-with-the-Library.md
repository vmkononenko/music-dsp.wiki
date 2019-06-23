Check [source code](https://github.com/vmkononenko/music-dsp/tree/dev/client) and you'll find a `client/` folder containing a pretty versatile tool for audio analysis with `libmusic-dsp`. It's also an easy way to debug new library functionality.

Compile the project with `-DWITH_CLIENT=1` and you'll get `lmclient` in the `bin/` dir (refer to [Setting Up Development Environment](https://github.com/vmkononenko/music-dsp/wiki/Setting-Up-Development-Environment) on how to build the project).

This article covers basic functionality. For more advanced nifty feature set check [Lmclient ‒ the Power of Console Audio Analysis](https://github.com/vmkononenko/music-dsp/wiki/Lmclient-‒-the-Power-of-Console-Audio-Analysis).

## Print time and frequency domain data

## Limitations
Lmclient uses `libsndfile` for opening files, hence file format support is limited to the list supported by the lib.

