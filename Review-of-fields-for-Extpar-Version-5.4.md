The replacement of the 4 Fortran modules extpar_emiss_to_buffer, extpar_cru_to_buffer, extpar_albedo_to_buffer and extpar_ndvi_to_buffer with Python/CDO scripts brought some changes in the resulting fields. This wiki entry should briefly summarize the main changes for each field. The fields mainly changed due to different remapping methods compared to the former Fortran implementation.  
These fields changed:
* NDVI, NDVI_MAX, NDVI_MRAT
* ALB_SAT, ALB_DRY
* ALB, ALUVD, ALNID
 * T_CL
 * EMISS_RAD

####  NDVI, NDVI_MAX, NDVI_MRAT
These field differ mainly at abrupt changes of the absolute values, e.g. at coastlines or in steep mountainous terrain from the Fortran implementation. In flatter or more homogeneous areas the fields are almost identical.  
A bell-shaped pattern across Europe was dicovered when plotting the differences between the new and the old fields. The origin of this pattern could not be determined, in-depth investigation was not conducted, because in the normal fields on does not see this bell-shaped pattern anyway. All feature describe above can be seen in the picture below, that shows the differences between the old and the new implementation of NDVI:   
<img width="500" alt="diff_bilinear_and_conservative" src="https://user-images.githubusercontent.com/39263956/82883460-b9acf800-9f42-11ea-9560-f2b4d55d3bfb.png">

#### ALB_SAT, ALB_DRY
Again these fields