## Introduction

A new digital elevation model (DEM) data set MERIT/REMA for use in EXTPAR and ICON has been implemented based on work by MPI Hamburg (MERIT, REMA processing),  BKG - Bundesamt für Kartographie und Geodäsie (REMA processing for use together with MERIT), and DWD (EXTPAR software modification).

MERIT is a multi-error-removed improved DEM (http://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/) provided in tiles of 30deg size. Together with the reference elevation model of Antarctica (REMA - https://www.pgc.umn.edu/data/rema/), processed by Bundesamt für Kartographie und Geodäsie (BKG) it provides a global DEM dataset in 90m resolution, which is a resolution improvement compared to the former used global DEM data from GLOBE (1km resolution - https://www.ngdc.noaa.gov/mgg/topo/globe.html)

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

### Difference MERIT/REMA to GLOBE from ``ncdiff`` and ``cdo`` and corresponding images

![Bildschirmfoto 2021-06-28 um 09 20 12](https://user-images.githubusercontent.com/29729271/123596185-1dfb5480-d7f2-11eb-91a1-dede73f414ff.png)

![diff_merit_globe_8](https://user-images.githubusercontent.com/29729271/123595586-5f3f3480-d7f1-11eb-9bdd-e39937cd5ca2.png)
![diff_merit_globe_5](https://user-images.githubusercontent.com/29729271/123595601-636b5200-d7f1-11eb-8efb-2a33abeb28d3.png)
![diff_merit_globe_4](https://user-images.githubusercontent.com/29729271/123595604-6403e880-d7f1-11eb-93ac-41601161c33a.png)
![diff_merit_globe_6](https://user-images.githubusercontent.com/29729271/123595599-62d2bb80-d7f1-11eb-87a1-fd545ee64174.png)
![diff_merit_globe_3](https://user-images.githubusercontent.com/29729271/123595606-649c7f00-d7f1-11eb-9845-27c8737540ea.png)
![diff_merit_globe_7](https://user-images.githubusercontent.com/29729271/123595594-623a2500-d7f1-11eb-94b5-a3403aea8a27.png)

# Update 2021_12_14

REMA DEM data for Antarctica were new processed by Astrid Schöne (DWD) based on ArcGIS system in order to achieve a coverage from -90deg to -60 degN and to be able to create 30deg tiles of the DEM with 36000x36000 grid points and a latitude increment of -8.3333333333333339E-004 deg over the whole globe. e.g as performed by Rene Redler (MPI Hamburg).

The output the EXTPAR module for orography is now 

    MERIT_S30-S60_E030-E060.nc4 Tilex  -30.0  -60.0   30.0   60.0 36000 36000  0.000833-.000833
    MERIT_S30-S60_E060-E090.nc4 Tiley  -30.0  -60.0   60.0   90.0 36000 36000  0.000833-.000833
    MERIT_S30-S60_E090-E120.nc4 Tilez  -30.0  -60.0   90.0  120.0 36000 36000  0.000833-.000833
    MERIT_S30-S60_E120-E150.nc4 Tile{  -30.0  -60.0  120.0  150.0 36000 36000  0.000833-.000833
    MERIT_S30-S60_E150-E180.nc4 Tile|  -30.0  -60.0  150.0  180.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_W180-W150.nc4 Tile}  -60.0  -90.0 -180.0 -150.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_W150-W120.nc4 Tile~  -60.0  -90.0 -150.0 -120.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_W120-W090.nc4 Tile^?  -60.0  -90.0 -120.0  -90.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_W090-W060.nc4 Tile<80>  -60.0  -90.0  -90.0  -60.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_W060-W030.nc4 Tile<81>  -60.0  -90.0  -60.0  -30.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_W030-E000.nc4 Tile<82>  -60.0  -90.0  -30.0   -0.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_E000-E030.nc4 Tile<83>  -60.0  -90.0    0.0   30.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_E030-E060.nc4 Tile<84>  -60.0  -90.0   30.0   60.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_E060-E090.nc4 Tile<85>  -60.0  -90.0   60.0   90.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_E090-E120.nc4 Tile<86>  -60.0  -90.0   90.0  120.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_E120-E150.nc4 Tile<87>  -60.0  -90.0  120.0  150.0 36000 36000  0.000833-.000833
    REMA_BKG_S60-S90_E150-E180.nc4 Tile<88>  -60.0  -90.0  150.0  180.0 36000 36000  0.000833-.000833
  Latitude increment for MERIT data, dlat =   -8.3333333333333339E-004

The differences of orography variables between GLOBE DEM and MERIT/REMA are now:

    -1 :       Date     Time   Level Gridsize    Miss :     Minimum        Mean     Maximum : Parameter nam
     1 : 0000-00-00 00:00:00       0  2949120       0 :    -0.99964   -0.048732     0.99989 : SSO_GAMMA
     2 : 0000-00-00 00:00:00       0  2949120       0 :     -2931.0     -14.511      3020.2 : SSO_OROMAX
     3 : 0000-00-00 00:00:00       0  2949120       0 :     -1683.0      5.4941      2381.8 : SSO_OROMIN
     4 : 0000-00-00 00:00:00       0  2949120       0 :    -0.56932   -0.012465     0.37873 : SSO_SIGMA
     5 : 0000-00-00 00:00:00       0  2949120       0 :     -675.74     -1.2133      873.37 : SSO_STDH
     6 : 0000-00-00 00:00:00       0  2949120       0 :     -3.1388   0.0049630      3.1369 : SSO_THETA
     7 : 0000-00-00 00:00:00       0  2949120       0 :     -8.7307  -0.0063733      8.9965 : Z0
     8 : 0000-00-00 00:00:00       0  2949120       0 :     -2093.3     0.83527      2214.8 : topography_c

Below are difference plots of orographic variables using the new processed REMA tiles as input for external parameters of 0026_R03B07_G grid.

![ncdiff_ORIG_MERIT_MPI_3](https://user-images.githubusercontent.com/29729271/145965407-992633ce-b8d6-4649-9501-7f0a4fb76e73.png)
![ncdiff_ORIG_MERIT_MPI_1](https://user-images.githubusercontent.com/29729271/145965426-e00335c1-830b-402f-af01-ac03c0d2ea9e.png)
![ncdiff_ORIG_MERIT_MPI_7](https://user-images.githubusercontent.com/29729271/145965438-df7dd522-99d3-4252-8b6a-ebb61846fcf0.png)
![ncdiff_ORIG_MERIT_MPI_5](https://user-images.githubusercontent.com/29729271/145965449-f967829c-b1e2-4189-b942-3e3c52fd22b6.png)
![ncdiff_ORIG_MERIT_MPI_4](https://user-images.githubusercontent.com/29729271/145965482-031c2644-d56b-4314-b900-28405853bb38.png)
![ncdiff_ORIG_MERIT_MPI_0](https://user-images.githubusercontent.com/29729271/145965496-9824ecbc-4d22-4c7a-85e0-010dbe837812.png)
![ncdiff_ORIG_MERIT_MPI_6](https://user-images.githubusercontent.com/29729271/145965471-1f684ba4-25ae-4fea-b8ac-8d532df38f04.png)
![ncdiff_ORIG_MERIT_MPI_2](https://user-images.githubusercontent.com/29729271/145965461-a79c8a62-0381-49da-b401-89d30e29c0a1.png)