## DataSet class

This class enables easy management of big time series for use with MFTWDFA and OU-process modeling.


### Constructor
* Inputs:
    * `name`: nametag to identify the dataset
    * `path`: file path of raw time series dataset
* Functionality:
    * assign inputs to appropriate properties
    * load time series data from file
    * clean data - average y-values with duplicate x's, flip time axis

### Properties

#### Data
* `data_ts`: data in 1D series form (xarray)
* `data_interp`: interpolated data in 1D series form (xarray)
* `data_mat`: data in periodic matrix form (xarray)

#### Modeling & interpolation
* `divs`: dictionary containing the following constants (given and derived):
    * `L`: time range of original data
    * `Pn`: number of periods to divide the time range into
    * `Pq`: number of points within each period
    * `Py`: period length in years
    * `Qn`: number of sectors total in the time range
    * `Qy`: time in years between interpolated points




### Methods

#### `model_setup`
converts 1D time series to interpolated & periodic matrix form




## Read/write functions (for data and MFTWDFA results)

#### `load_data`
Load cleaned 1D time-series data from data file, into a variable in code environment

#### `write_ff`
Write fluctuation-function data to text file, to save MFTWDFA output for future use

#### `read_ff`
Read fluctuation-function data from text file, rather than running MFTWDFA again