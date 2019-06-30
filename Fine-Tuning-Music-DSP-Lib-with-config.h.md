The library under the hood is full of nifty features learned from scientific studies and experiments. There is no silver bullet configuration which would cover all cases, but some will work better than the others.

This article explains what each parameter is meant for so you can grasp how it can serve your application.

## Window Group

| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_WINDOW_SIZE|no coded limits, use reasonable values e.g. `[1024..16384]`|Size of chunks to chop input audio before analysis.|
|CFG_WINDOW_FUNC|WINDOW_FUNC_RECTANGULAR<br>WINDOW_FUNC_BLACKMAN<br>WINDOW_FUNC_HAMMING<br>WINDOW_FUNC_HANN|Window function to be applied before doing a [Time-Frequency Transform](#Time-Frequency Transform)|

## Beat Detection Group

| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|CFG_DYNAMIC_WINDOW|defined or undefined|Enables or disables automatic window size selection in `getSegments()`.<br>See [CFG_DYNAMIC_WINDOW](#CFG_DYNAMIC_WINDOW)|
|CFG_BEAT_INTERVAL_MIN<br>CFG_BEAT_INTERVAL_MAX|no coded limits, use reasonable values e.g. `[4096..8192]`|Define granularity of the automatically detected beat grid. Refer to the [corresponding wiki section](https://github.com/vmkononenko/music-dsp/wiki/Lmclient-%E2%80%92-the-Power-of-Console-Audio-Analysis#beat-detection) for an example.|

### CFG_DYNAMIC_WINDOW

## Time-Frequency Transform

| Parameter | Range of Values | Description |
|-----------|-----------------|-------------|
|           |                 |             |
|           |                 |             |
|           |                 |             |
|           |                 |             |

#ifndef CFG_TFT_TYPE
#define CFG_TFT_TYPE TFT_TYPE_CONSTANTQ
#endif /* CFG_TFT_TYPE */

#ifndef CFG_USE_HMM_TPLS
#define CFG_USE_HMM_TPLS 0
#endif /* CFG_USE_HMM_TPLS */


#ifndef CFG_HOPS_PER_WINDOW
#define CFG_HOPS_PER_WINDOW 1
#endif /* CFG_HOPS_PER_WINDOW */

#ifndef CFG_FFT_SIZE
#define CFG_FFT_SIZE        ((uint32_t)8192)
#endif /* CFG_FFT_SIZE */

#ifndef CFG_FFT_AVG_WINDOW
#define CFG_FFT_AVG_WINDOW 2
#endif /* CFG_FFT_AVG_WINDOW */

#ifndef CFG_FFT_HPS_HARMONICS
#define CFG_FFT_HPS_HARMONICS   3
#endif /* CFG_FFT_HPS_HARMONICS */


#ifndef CFG_PITCH_PRECISION_THRESHOLD
/** @brief Determines pitch detection precision measured in octaves
 * If validated frequency does not fulfill precision requirements
 * it is treated as invalid (not reliable value)
 */
#define CFG_PITCH_PRECISION_THRESHOLD   ((double)0.35)
#endif /* CFG_PITCH_PRECISION_THRESHOLD */

#ifndef CFG_MA_FILT_DF_DEFAULT
/**
 * @brief Default downsampling factor for the MAFilter
 */
#define CFG_MA_FILT_DF_DEFAULT    15
#endif /* CFG_MA_FILT_DF_DEFAULT */

#ifndef CFG_BEAT_INTERVAL_MIN
#define CFG_BEAT_INTERVAL_MIN 4096
#endif /* CFG_BEAT_INTERVAL_MIN */

#ifndef CFG_BEAT_INTERVAL_MAX
#define CFG_BEAT_INTERVAL_MAX 8192
#endif /* CFG_BEAT_INTERVAL_MAX */

#ifndef CFG_SILENCE_THRESHOLD_DB
#define CFG_SILENCE_THRESHOLD_DB -34
#endif /* CFG_SILENCE_THRESHOLD_DB */

#ifndef CFG_PCP_CHANGE_THRESHOLD
#define CFG_PCP_CHANGE_THRESHOLD    1.4f
#endif

/**
 * Special value 0 means that self-transition probability (e.g. C -> C) is equal
 * to transition probability to any other chord
 */
#ifndef CFG_CHORD_SELF_TRANSITION_P
#define CFG_CHORD_SELF_TRANSITION_P 0.1f
#endif /* CFG_CHORD_SELF_TRANSITION_P */

/** @} */


