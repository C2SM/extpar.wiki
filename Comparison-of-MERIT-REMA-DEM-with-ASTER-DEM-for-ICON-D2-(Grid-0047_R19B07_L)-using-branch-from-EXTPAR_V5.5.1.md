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

Comparison of orography parameters ``topography_c``, ``SSO_STDH``, ``SSO_SIGMA``, ``SSO_THETA``, ``SSO_OROMIN``, ``Z0`` for ASTER-DEM (left) and MERIT/REMA-DEM (right).


![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_6](https://user-images.githubusercontent.com/29729271/124582961-d5c3de00-de52-11eb-82d7-e0c2aad74943.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_3](https://user-images.githubusercontent.com/29729271/124582988-dc525580-de52-11eb-93c0-0f2cc0c8c67c.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_2](https://user-images.githubusercontent.com/29729271/124582991-dd838280-de52-11eb-9a0e-f833e734515d.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_4](https://user-images.githubusercontent.com/29729271/124582982-da889200-de52-11eb-8de8-f2a526568952.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_1](https://user-images.githubusercontent.com/29729271/124583685-9fd32980-de53-11eb-8594-a31fd7f08691.png)

![external_parameter_icon_icon_grid_0047_R19B07_L_tiles_FULL_5](https://user-images.githubusercontent.com/29729271/124582971-d8263800-de52-11eb-98b5-ce18e57eec40.png)

### Difference MERIT/REMA to ASTER from ``ncdiff`` and ``cdo`` and corresponding images

![Bildschirmfoto 2021-07-06 um 12 41 34](https://user-images.githubusercontent.com/29729271/124587146-977ced80-de57-11eb-8afd-9b38d0174fc5.png)

![diff_merit_orig_8](https://user-images.githubusercontent.com/29729271/124585091-423fdc80-de55-11eb-9852-e6fa3834dabe.png)
![diff_merit_orig_5](https://user-images.githubusercontent.com/29729271/124585105-45d36380-de55-11eb-9e20-5760fc39d92a.png)
![diff_merit_orig_4](https://user-images.githubusercontent.com/29729271/124585108-466bfa00-de55-11eb-9f1c-6cb1627bf485.png)
![diff_merit_orig_6](https://user-images.githubusercontent.com/29729271/124585098-4409a000-de55-11eb-9d58-b4e99c65a905.png)
![diff_merit_orig_3](https://user-images.githubusercontent.com/29729271/124585112-47049080-de55-11eb-8cde-2bbd03cb4cd9.png)
![diff_merit_orig_7](https://user-images.githubusercontent.com/29729271/124585096-42d87300-de55-11eb-90f8-99ffb03196d2.png)



