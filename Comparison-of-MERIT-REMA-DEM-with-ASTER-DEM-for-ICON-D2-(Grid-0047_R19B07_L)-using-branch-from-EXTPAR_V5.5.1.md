## Introduction

A new digital elevation model (DEM) data set MERIT/REMA for use in EXTPAR and ICON has been implemented based on work by MPI Hamburg (MERIT, REMA processing),  BKG - Bundesamt für Kartographie und Geodäsie (REMA processing for use together with MERIT), and DWD (EXTPAR software modification).

MERIT is a multi-error-removed improved DEM (http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/) provided in tiles of 30deg size. Together with the reference elevation model of Antarctica (REMA - https://www.pgc.umn.edu/data/rema/), processed by Bundesamt für Kartographie und Geodäsie (BKG) it provides a global DEM dataset in 90m resolution, which is an coverage improvement compared to the -60 -- 60 deg latitude existing former used Hi-Res DEM data from ASTER (30m resolution - https://asterweb.jpl.nasa.gov/gdem.asp)

To use MERIT/REMA in EXTPAR above V5.5.1 the namelist switch **itopo_type = 3** was introduced. The namelist for DEM data processing in EXTPAR using the data of MERIT/REMA for ICON-D2 domain is given below. 

``&oro_runcontrol``

``lcompute_sgsl = .FALSE.``

``/``

``&orography_io_extpar``

``  orography_buffer_file = 'topography_BUFFER.nc'``

``  orography_output_file = 'topography_OUTPUT.nc'``

``/``

``&orography_raw_data``

 ``itopo_type = 3``

`` lsso_param = .TRUE.``

`` lsubtract_mean_slope = .FALSE.``

`` raw_data_orography_path = './'``

 ``ntiles_column = 2``

 ``ntiles_row = 1``

 ``topo_files = 'MERIT_N60-N30_W030-E000.nc4' 'MERIT_N60-N30_E000-E030.nc4' ``

``/``

## Results

Comparison of orography parameters ``topography_c``, ``SSO_STDH``, ``SSO_SIGMA``, ``SSO_THETA``, ``SSO_OROMIN``, ``Z0`` for GLOBE-DEM (left) and MERIT/REMA-DEM (right).

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_6](https://user-images.githubusercontent.com/29729271/123593970-649b7f80-d7ef-11eb-95de-b4db4a53ee7b.png)

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_3](https://user-images.githubusercontent.com/29729271/123593982-67967000-d7ef-11eb-92a8-80ec9c47b82e.png)

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_2](https://user-images.githubusercontent.com/29729271/123593985-682f0680-d7ef-11eb-862c-8723ddca9955.png)

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_4](https://user-images.githubusercontent.com/29729271/123593979-66fdd980-d7ef-11eb-99bb-01fd38304fd4.png)



