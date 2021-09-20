## MFTWDFA algorithm

<u>what it does</u>: outputs a function whose slope tells you what color of noise characterizes a stochastic time series at different time scales

<u>how it does</u>: looks for self-similar noise behavior with different scaling factors (*multi-fractal*) by accounting for time correlation decay (*time-weighted*), forcing the time series to be stationary (*detrended*), and then looking at the way fluctuations around the mean behavior scale in time (*fluctuation analysis*)

<u>steps:</u>
* [`interp`](#interp): interpolate data to make x-axis equally spaced
* [`prof`](#prof): build cumulative profile of data to convert from noise-like to walk-like behavior
* [`wfit`](#wfit): fit a weighted polynomial to find smoothed background behavior
* [`fluct`](#fluct): calculate fluctuation function whose scaling determines noise color



## Functions

#### `interp`
interpolates

#### `prof`

#### `wfit`

#### `fluct`

#### `slope`
analyze slopes of fluctuation function, output distinct Hurst exponents & timescale bounds



