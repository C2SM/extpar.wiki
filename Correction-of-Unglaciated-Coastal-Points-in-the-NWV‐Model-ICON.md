In the ICON physiographic data of Antarctica, a notable update was made to improve the representation of coastal regions. Specifically, the correction addressed the classification of unglaciated coastal points along the Antarctic continent.

Prior to this adjustment, some coastal areas in the model were inaccurately represented as glaciated, despite local observational data indicating the absence of ice in those regions. This misalignment stemmed used data sets in the model's initial physiographic dataset processor EXTPAR. By post-processing the data to better reflect the true extent of unglaciated zones—such as rocky outcrops and ice-free coastal plains—the updated model achieved improved consistency with ground-based observations and satellite measurements.

The preprocessing in the ICON model (G. Zängl):

                     ! Test: reset partial land points along Antarctic coast from glacier to bare soil
                     IF (p_patch(jg)%cells%center(jc,jb)%lat*rad2deg < -60._wp .AND. &
                         ext_data(jg)%atm%fr_land(jc,jb) < 0.95_wp             .AND. &
                          ext_data(jg)%atm%topography_c(jc,jb) < 100._wp )     THEN
                       ext_data(jg)%atm%lc_class_t(jc,jb,i_lu) = ext_data(jg)%atm%i_lc_bare_soil
                       ext_data(jg)%atm%fr_glac(jc,jb)     = 0._wp
                       ext_data(jg)%atm%soiltyp(jc,jb)  = 2
                       ext_data(jg)%atm%soiltyp_t(jc,jb,i_lu)  = 2
                     ENDIF 

was moved to the EXTPAR consistency check by:

!------------------------------------------------------------------------------------------

!------------- soil data consistency ------------------------------------------------------

!------------------------------------------------------------------------------------------


  DO k=1,tg%ke

      DO j=1,tg%je

        DO i=1,tg%ie

         IF (lat_geo(i,j,k) < -60._wp     .AND. &

             fr_land_lu(i,j,k)  < 0.95_wp .AND. &

             hh_topo(i,j,k) < 100._wp  ) THEN

         lu_class_fraction(i,j,k,ilu_bare_soil) = lu_class_fraction(i,j,k,ilu_bare_soil) + &

            lu_class_fraction(i,j,k,ilu_snow_ice) ! add always wrong ice frac to bare soil

         lu_class_fraction(i,j,k,ilu_snow_ice) = 0._wp

         soiltype_fao(i,j,k) = 2

        END IF

        END DO

     END DO

  END DO


