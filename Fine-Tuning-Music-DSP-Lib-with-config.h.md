The library under the hood is full of nifty features learned from scientific studies and experiments. There is no silver bullet configuration which would cover all cases, but some will work better than the others.

This article explains what each parameter is meant for so you can grasp how it can serve your application.

## Window Group

| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_WINDOW_SIZE|no coded limits, use reasonable values e.g. `[1024..16384]`|Size of chunks to chop input audio before analysis.<br>Not used when [CFG_DYNAMIC_WINDOW](#CFG_DYNAMIC_WINDOW) is set.|
|CFG_WINDOW_FUNC|WINDOW_FUNC_RECTANGULAR<br>WINDOW_FUNC_BLACKMAN<br>WINDOW_FUNC_HAMMING<br>WINDOW_FUNC_HANN|Window function to be applied before doing a [Time-Frequency Transform](#time-frequency-transform-group)|
|CFG_HOPS_PER_WINDOW|integer value, preferably divisor of the window size|Instead of slicing audio window by window slide over it using `(window_size / CFG_HOPS_PER_WINDOW)` increments, while still processing window_size length.|

## Beat Detection Group

| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_DYNAMIC_WINDOW|defined or undefined|Enables or disables automatic window size selection in `getSegments()`.|
|CFG_BEAT_INTERVAL_MIN<br>CFG_BEAT_INTERVAL_MAX|no coded limits, use reasonable values e.g. `[4096..8192]`|Define granularity of the automatically detected beat grid. Refer to the [corresponding wiki section](https://github.com/vmkononenko/music-dsp/wiki/Lmclient-%E2%80%92-the-Power-of-Console-Audio-Analysis#beat-detection) for an example.|
|CFG_SILENCE_THRESHOLD_DB|no coded value|Everything below this value in DB is considered as silence from the envelope point of view. Check Envelope::isSilence() implementation.|

## Time-Frequency Transform Group

| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_TFT_TYPE|TFT_TYPE_FFT<br>TFT_TYPE_CONSTANTQ|Specifies time-frequency transform to be used: either internal implementation of the Fast Fourier Transform or Constant Q Transform (`ext/cqtt` is an [external project](https://github.com/cannam/constant-q-cpp)). `TFT` interface from `tft.h` makes sure that switching between the two does not require extra coding.|
|CFG_FFT_SIZE|use reasonable power of 2, e.g. `[1024..16384]`|Specifies FFT window size.|
|CFG_FFT_AVG_WINDOW|integer value|Specifies averaging window for FFT results for denoising purposes.<br>See [Spectral Analysis of Signals](http://www.dspguide.com/ch9/1.htm) chapter of [dspguide.com](dspguide.com).|
|CFG_FFT_HPS_HARMONICS|integer value|Downsampling factor in the Harmonic Product Spectrum polynomial.<br>See _"Automatic Chord Recognition from Audio Using Enhanced Pitch Class Profile"_ paper by Kyogu Lee for more info.|

## Filters Group
| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_MA_FILT_DF_DEFAULT|integer value|Default downsamling factor for the moving average filter `MAFilter.`|

## HMM Chord Detection Group
| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_USE_HMM_TPLS|0 or 1|Setting to one tells `ChordDetector` to use chord templates from `chord_tpls_hmm.h` (trained with `tools/tct_hmm.py`).<br>Setting to 0 will set `CFG_CHORD_SELF_TRANSITION_P` for self transition probability and `(1 - CFG_CHORD_SELF_TRANSITION_P) / (chords_total - 1)` for the rest of chords.|
|CFG_CHORD_SELF_TRANSITION_P|[0-1)|Special value 0 means that self-transition probability (e.g. C -> C) is equal to transition probability to any other chord.|

## Misc
| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_PITCH_PRECISION_THRESHOLD|(0..1)|Determines pitch detection precision measured in octaves. If validated frequency does not fulfill precision requirements it is treated as invalid (not reliable value).|