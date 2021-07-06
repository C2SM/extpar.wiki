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


![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_6](https://user-images.githubusercontent.com/29729271/124582961-d5c3de00-de52-11eb-82d7-e0c2aad74943.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_3](https://user-images.githubusercontent.com/29729271/124582988-dc525580-de52-11eb-93c0-0f2cc0c8c67c.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_2](https://user-images.githubusercontent.com/29729271/124582991-dd838280-de52-11eb-9a0e-f833e734515d.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_4](https://user-images.githubusercontent.com/29729271/124582982-da889200-de52-11eb-8de8-f2a526568952.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_1](https://user-images.githubusercontent.com/29729271/124583685-9fd32980-de53-11eb-8594-a31fd7f08691.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_5](https://user-images.githubusercontent.com/29729271/124582971-d8263800-de52-11eb-98b5-ce18e57eec40.png)

### Difference MERIT/REMA to GLOBE from ``ncdiff`` and ``cdo`` and corresponding images

![Bildschirmfoto 2021-06-28 um 09 20 12](https://user-images.githubusercontent.com/29729271/123596185-1dfb5480-d7f2-11eb-91a1-dede73f414ff.png)

![diff_merit_globe_8](https://user-images.githubusercontent.com/29729271/123595586-5f3f3480-d7f1-11eb-9bdd-e39937cd5ca2.png)
![diff_merit_globe_5](https://user-images.githubusercontent.com/29729271/123595601-636b5200-d7f1-11eb-8efb-2a33abeb28d3.png)
![diff_merit_globe_4](https://user-images.githubusercontent.com/29729271/123595604-6403e880-d7f1-11eb-93ac-41601161c33a.png)
![diff_merit_globe_6](https://user-images.githubusercontent.com/29729271/123595599-62d2bb80-d7f1-11eb-87a1-fd545ee64174.png)
![diff_merit_globe_3](https://user-images.githubusercontent.com/29729271/123595606-649c7f00-d7f1-11eb-9845-27c8737540ea.png)
![diff_merit_globe_7](https://user-images.githubusercontent.com/29729271/123595594-623a2500-d7f1-11eb-94b5-a3403aea8a27.png)
