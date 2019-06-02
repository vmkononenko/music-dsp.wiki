This page explains how to configure Eclipse IDE for working on Music DSP project.
## Importing CMake project
1. Generate project directory:
   ```cd <projects_parent>
   mkdir music-dsp-build
   cmake -G"Eclipse CDT4 - Unix Makefiles" -DWITH_CLIENT=y -DWITH_TESTS=y -D CMAKE_BUILD_TYPE=Debug -DCMAKE_ECLIPSE_VERSION=4.9.0 ../music-dsp
   ```
2. Import project following the [Eclipse_CDT4_Generator tutorial](https://gitlab.kitware.com/cmake/community/wikis/doc/editors/Eclipse-CDT4-Generator).

## Run configurations

### Arbitrary audio file
1. Navigate to Run -> Run Configurations...
1. Select C/C++ Application and press new launch configuration
1. Change name appropriately
1. In Main tab click search project
1. Select lmclient
1. In arguments tab add lmclient argument you want to debug, e.g. `-c /path/to/audio/file.wav` to debug chord recognition

Check `lmclient -h` for the list of available options.

### CUTE tests
Install CUTE plugin for Eclipse using [tutorial](http://www.cute-test.com/projects/cute/wiki/CUTE_Installation_and_System_Requirements). Then:
1. Navigate to Run -> Run Configurations...
1. Select CUTE Test and press new launch configuration
1. Change name, e.g. "Chord tests"
1. In Main tab click search project
1. Select tests
1. In arguments tab add `--chord` argument
1. In Environment tab click new, set Name: LM_TEST_FILES_DIR, Value:
   ```
   ${workspace_loc:/MusicDsp-Debug@music-dsp-build/[Source directory]/tests/test_sounds}
   ```

For the list of currently supported arguments check `main()` in _music-dsp/tests/src/test_run.cpp_.

## Debug configurations
1. Select Run -> Debug Configurations...
1. Follow steps from [[Run configurations section|https://github.com/vmkononenko/music-dsp/wiki/Setting-UP-Eclipse-IDE#arbitrary-audio-file]].