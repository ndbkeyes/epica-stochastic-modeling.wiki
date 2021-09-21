## Multi-fractal detrended fluctuation analysis (MFTWDFA) algorithm

MFTWDFA outputs a function whose slope tells you what color of noise characterizes a stochastic time series at different time scales.

It works by looking for self-similar noise behavior across scales (*multi-fractal*) in a way that accounts for time correlation decay (*time-weighted*) and non-stationary (*detrended*), and then looking at the way fluctuations around the mean behavior scale in time (*fluctuation analysis*)

<u>Algorithm steps:</u>
* interpolate data to equal spacing in time (part of [`model_setup`](Data-management#model_setup) in [`DataSet`](Data-management#dataset-class))
* build cumulative profile of data to convert from noise-like to walk-like behavior ([`profile`](#profile) in [`MftwdfaAlg`](#mftwdfaalg-mixin-class))
* fit a moving-window weighted polynomial to find smoothed background behavior ([`wfit`](#wfit) in [`MftwdfaAlg`](#mftwdfaalg-mixin-class))
* calculate & output fluctuation function whose scaling determines noise color ([`mftwdfa`](#mftwdfa) in [`MftwdfaAlg`](#mftwdfaalg-mixin-class))



## MftwdfaAlg mixin class

#### `profile`

#### `wfit`
Weighted 

#### `mftwdfa`
Run all the steps of the MFTWDFA algorithm and output the fluctuation function

#### `slope`
Analyze slopes of fluctuation function, output distinct Hurst exponents & timescale bounds