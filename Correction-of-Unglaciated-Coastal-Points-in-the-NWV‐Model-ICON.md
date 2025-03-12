In the physiographic data of the ICON model for Antarctica, a significant update was implemented to enhance the representation of coastal regions. Specifically, the correction targeted the classification of unglaciated coastal points along the Antarctic continent.

## Background of the Adjustment

Prior to this update, certain coastal areas in the model were inaccurately classified as glaciated, despite local observational data indicating the absence of ice in these regions. This misalignment originated from the datasets initially used in the model’s physiographic data processor, EXTPAR. By post-processing the data to more accurately reflect the true extent of unglaciated zones—such as rocky outcrops and ice-free coastal plains—the updated model achieved greater consistency with ground-based observations.
## Technical Implementation

The preprocessing in the ICON model (developed by G. Zängl) was originally implemented as follows:

`! Test: Reset partial land points along the Antarctic coast from glacier to bare soil`

`IF (p_patch(jg)%cells%center(jc,jb)%lat*rad2deg < -60._wp .AND. &`

    `ext_data(jg)%atm%fr_land(jc,jb) < 0.95_wp             .AND. &`

    `ext_data(jg)%atm%topography_c(jc,jb) < 100._wp )     THEN`

  `ext_data(jg)%atm%lc_class_t(jc,jb,i_lu) = ext_data(jg)%atm%i_lc_bare_soil`

  `ext_data(jg)%atm%fr_glac(jc,jb)     = 0._wp`

  `ext_data(jg)%atm%soiltyp(jc,jb)  = 2`

  `ext_data(jg)%atm%soiltyp_t(jc,jb,i_lu)  = 2`

`ENDIF`

This logic was later moved to the EXTPAR consistency check:

`!------------------------------------------------------------------------------------------`

`!------------- Soil data consistency ------------------------------------------------------`

`!------------------------------------------------------------------------------------------`

`DO k=1,tg%ke`

  `DO j=1,tg%je`

    `DO i=1,tg%ie`

     `IF (lat_geo(i,j,k) < -60._wp     .AND. &`

         `fr_land_lu(i,j,k)  < 0.95_wp .AND. &`

         `hh_topo(i,j,k) < 100._wp  ) THEN`

       `lu_class_fraction(i,j,k,ilu_bare_soil) = lu_class_fraction(i,j,k,ilu_bare_soil) + &`

          `lu_class_fraction(i,j,k,ilu_snow_ice) ! Add always wrong ice fraction to bare soil`

       `lu_class_fraction(i,j,k,ilu_snow_ice) = 0._wp`

       `soiltype_fao(i,j,k) = 2`

     `END IF`

    `END DO`

  `END DO`

`END DO`


## Differences in Albedo, Land Use Classes, and Soil Type

The adjustment resulted in noticeable differences across several parameters:

   **Albedo:** The reclassification from glaciated to unglaciated surfaces (e.g., bare soil) altered the albedo, as ice has a higher reflectivity than rocky or earthy surfaces.

   **Land Use Classes:** The land use class shifted from "snow/ice" (ilu_snow_ice) to "bare soil" (ilu_bare_soil), providing a more accurate representation of actual surface conditions.

   **Soil Type:** The soil type was set to a value of 2 (corresponding to a specific soil type per FAO classification), better reflecting the physical properties of unglaciated soil.

These changes enhance the model’s accuracy near coastal areas and improve its alignment with real-world observations.


Difference of EXTPAR NetCDF for Grid 0026_R03B07_G (corrected-original)
![Screenshot_20250312_131815](https://github.com/user-attachments/assets/6eea0ae3-3ce3-4fd0-bfcc-4eb672bb70a5)


![diff_ALB_1_1](https://github.com/user-attachments/assets/748cdfa0-a29c-4673-84c0-dbc155971328)
![diff_ALNID_1_1](https://github.com/user-attachments/assets/a01c0aaf-1adb-4ee2-bdc9-d9423c5667dc)
![diff_ALUVD_time1_1](https://github.com/user-attachments/assets/6f1a7248-ef89-4ae9-95d0-0ce96327f01e)
![diff_LU_CLASS_EXP-ORIG_19_0](https://github.com/user-attachments/assets/5b9a03e0-134e-4b0e-9304-a01a7ea0acd1)
![diff_LU_CLASS_EXP-ORIG_21_0](https://github.com/user-attachments/assets/b399a62d-381c-493f-b081-739fe8ece4e9)
![diff3_25](https://github.com/user-attachments/assets/8cc7c5be-1370-42d1-a0e6-6e06d7c40e3d)
