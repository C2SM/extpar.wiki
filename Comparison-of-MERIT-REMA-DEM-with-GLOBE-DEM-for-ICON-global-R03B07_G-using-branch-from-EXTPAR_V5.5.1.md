## Introduction

MERIT is a multi-error-removed improved DEM (http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/). Together with the reference elevation model of Antarctica (REMA - https://www.pgc.umn.edu/data/rema/), processed by Bundesamt für Kartographie und Geodäsie (BKG) it provides a global DEM dataset in 90m resolution.

To use MERIT/REMA in EXTPAR above V5.5.1 the namelist switch **itopo_type = 3** was introduced. The namelist for DEM data processing in EXTPAR using the global data of MERIT/REMA is given below. Using the batch system on ``rcl.dwd.de`` with 16 Open-MP processes, it takes about 2 hours to process the global data for grid ``0026_R03B07_G``.

``&oro_runcontrol``

``lcompute_sgsl = .FALSE.``

``/``

``&orography_io_extpar``

``  orography_buffer_file = 'topography_BUFFER.nc'``

``  orography_output_file = 'topography_OUTPUT.nc'``

``/``

``&orography_raw_data``

 ``itopo_type = 3``

 ``lsso_param = .TRUE.``

 ``lsubtract_mean_slope = .FALSE.``

 ``raw_data_orography_path = './'``

`` ntiles_column = 12``

`` ntiles_row = 6``

 ``topo_files = 'MERIT_N90-N60_W180-W150.nc4' 'MERIT_N90-N60_W150-W120.nc4' 'MERIT_N90-N60_W120-W090.nc4' 'MERIT_N90-N60_W090-W060.nc4' 'MERIT_N90-N60_W060-W030.nc4' 'MERIT_N90-N60_W030-E000.nc4' 'MERIT_N90-N60_E000-E030.nc4' 'MERIT_N90-N60_E030-E060.nc4' 'MERIT_N90-N60_E060-E090.nc4' 'MERIT_N90-N60_E090-E120.nc4' 'MERIT_N90-N60_E120-E150.nc4' 'MERIT_N90-N60_E150-E180.nc4' 'MERIT_N60-N30_W180-W150.nc4' 'MERIT_N60-N30_W150-W120.nc4' 'MERIT_N60-N30_W120-W090.nc4' 'MERIT_N60-N30_W090-W060.nc4' 'MERIT_N60-N30_W060-W030.nc4' 'MERIT_N60-N30_W030-E000.nc4' 'MERIT_N60-N30_E000-E030.nc4' 'MERIT_N60-N30_E030-E060.nc4' 'MERIT_N60-N30_E060-E090.nc4' 'MERIT_N60-N30_E090-E120.nc4' 'MERIT_N60-N30_E120-E150.nc4' 'MERIT_N60-N30_E150-E180.nc4' 'MERIT_N30-N00_W180-W150.nc4' 'MERIT_N30-N00_W150-W120.nc4' 'MERIT_N30-N00_W120-W090.nc4' 'MERIT_N30-N00_W090-W060.nc4' 'MERIT_N30-N00_W060-W030.nc4' 'MERIT_N30-N00_W030-E000.nc4' 'MERIT_N30-N00_E000-E030.nc4' 'MERIT_N30-N00_E030-E060.nc4' 'MERIT_N30-N00_E060-E090.nc4' 'MERIT_N30-N00_E090-E120.nc4' 'MERIT_N30-N00_E120-E150.nc4' 'MERIT_N30-N00_E150-E180.nc4' 'MERIT_N00-S30_W180-W150.nc4' 'MERIT_N00-S30_W150-W120.nc4' 'MERIT_N00-S30_W120-W090.nc4' 'MERIT_N00-S30_W090-W060.nc4' 'MERIT_N00-S30_W060-W030.nc4' 'MERIT_N00-S30_W030-E000.nc4' 'MERIT_N00-S30_E000-E030.nc4' 'MERIT_N00-S30_E030-E060.nc4' 'MERIT_N00-S30_E060-E090.nc4' 'MERIT_N00-S30_E090-E120.nc4' 'MERIT_N00-S30_E120-E150.nc4' 'MERIT_N00-S30_E150-E180.nc4' 'MERIT_S30-S60_W180-W150.nc4' 'MERIT_S30-S60_W150-W120.nc4' 'MERIT_S30-S60_W120-W090.nc4' 'MERIT_S30-S60_W090-W060.nc4' 'MERIT_S30-S60_W060-W030.nc4' 'MERIT_S30-S60_W030-E000.nc4' 'MERIT_S30-S60_E000-E030.nc4' 'MERIT_S30-S60_E030-E060.nc4' 'MERIT_S30-S60_E060-E090.nc4' 'MERIT_S30-S60_E090-E120.nc4' 'MERIT_S30-S60_E120-E150.nc4' 'MERIT_S30-S60_E150-E180.nc4' 'REMA_BKG_S60-S90_W180-W150.nc4' 'REMA_BKG_S60-S90_W150-W120.nc4' 'REMA_BKG_S60-S90_W120-W090.nc4' 'REMA_BKG_S60-S90_W090-W060.nc4' 'REMA_BKG_S60-S90_W060-W030.nc4' 'REMA_BKG_S60-S90_W030-E000.nc4' 'REMA_BKG_S60-S90_E000-E030.nc4' 'REMA_BKG_S60-S90_E030-E060.nc4' 'REMA_BKG_S60-S90_E060-E090.nc4' 'REMA_BKG_S60-S90_E090-E120.nc4' 'REMA_BKG_S60-S90_E120-E150.nc4' 'REMA_BKG_S60-S90_E150-E180.nc4' `` 

``/``

## Results

Comparison of orography parameters ``topography_c``, ``SSO_STDH``, ``SSO_SIGMA``, ``SSO_THETA``, ``SSO_OROMIN``, ``Z0`` for GLOBE-DEM (left) and MERIT/REMA-DEM (right).

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_6](https://user-images.githubusercontent.com/29729271/123593970-649b7f80-d7ef-11eb-95de-b4db4a53ee7b.png)

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_3](https://user-images.githubusercontent.com/29729271/123593982-67967000-d7ef-11eb-92a8-80ec9c47b82e.png)

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_2](https://user-images.githubusercontent.com/29729271/123593985-682f0680-d7ef-11eb-862c-8723ddca9955.png)

![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_4](https://user-images.githubusercontent.com/29729271/123593979-66fdd980-d7ef-11eb-99bb-01fd38304fd4.png)



![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_1](https://user-images.githubusercontent.com/29729271/123593578-f5259000-d7ee-11eb-8603-6dec0921f645.png)


![external_parameter_icon_icon_grid_0026_R03B07_G_tiles_FULL_5](https://user-images.githubusercontent.com/29729271/123593975-65ccac80-d7ef-11eb-8a51-6a61c65b10af.png)

``    51 : 1111-01-11 00:00:00       0  2949120       0 :     -3204.7     -6.6803      3464.3 : SSO_OROMIN``    
``    52 : 1111-01-11 00:00:00       0  2949120       0 :    -0.41058    0.012603      2.5027 : SSO_SIGMA  ``   
    53 : 1111-01-11 00:00:00       0  2949120       0 :     -999.52      1.4102      1233.4 : SSO_STDH      
    54 : 1111-01-11 00:00:00       0  2949120       0 :     -3.1404  -0.0045075      3.1380 : SSO_THETA     
    55 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : TOPO_CLIM     
    56 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : T_2M_CLIM     
    57 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : T_CL          
    58 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : T_SEA         
    59 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : URBAN         
    60 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : W_SNOW        
    61 : 1111-01-11 00:00:00       0  2949120       0 :     -9.0000   0.0064570      9.0000 : Z0            
    62 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : clat          
    63 : 1111-01-11 00:00:00       0  2949120       0 :      0.0000      0.0000      0.0000 : clon          
    64 : 1111-01-11 00:00:00       0  2949120       0 :     -89.913  3.2338e-13      89.913 : lat           
    65 : 1111-01-11 00:00:00       0  2949120       0 :     -180.00  0.00024414      180.00 : lon           
    66 : 1111-01-11 00:00:00       0  2949120       0 :     -3086.3     -1.7517      3287.2 : topography_c  


![diff_merit_globe_8](https://user-images.githubusercontent.com/29729271/123595586-5f3f3480-d7f1-11eb-9bdd-e39937cd5ca2.png)
![diff_merit_globe_7](https://user-images.githubusercontent.com/29729271/123595594-623a2500-d7f1-11eb-94b5-a3403aea8a27.png)
![diff_merit_globe_6](https://user-images.githubusercontent.com/29729271/123595599-62d2bb80-d7f1-11eb-87a1-fd545ee64174.png)
![diff_merit_globe_5](https://user-images.githubusercontent.com/29729271/123595601-636b5200-d7f1-11eb-8efb-2a33abeb28d3.png)
![diff_merit_globe_4](https://user-images.githubusercontent.com/29729271/123595604-6403e880-d7f1-11eb-93ac-41601161c33a.png)
![diff_merit_globe_3](https://user-images.githubusercontent.com/29729271/123595606-649c7f00-d7f1-11eb-9845-27c8737540ea.png)
![diff_merit_globe_2](https://user-images.githubusercontent.com/29729271/123595607-649c7f00-d7f1-11eb-8469-a34c903ce06f.png)
![diff_merit_globe_1](https://user-images.githubusercontent.com/29729271/123595609-65351580-d7f1-11eb-8ac7-abb31cec7d0f.png)

