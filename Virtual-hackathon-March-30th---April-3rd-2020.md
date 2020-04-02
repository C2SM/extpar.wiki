# The week planned

Participants: Katie (ETHZ), Jonas (ETHZ), Juergen (DWD), Uwe (MPIM), Luis (MPIM)

_Next meeting: April 2nd, 2020 - 9:00_

**Remember to branch off develop!**

## git-lfs for input data

1. Luis: Contact DKRZ about the howto taking into account the 2.5 TB space requirement: 
   * _have send email after the vc to get support, no answer yet_
   * _10 TB are available and I know all the required howtos_
   * _There is a restriction of 5 GB max per file_
   * **DONE: Repo created and tested (Jonas, Luis)**
2. Jonas, Juergen: work on the directory hierarchy/layout, ASTER data need to be compressed/decompressed on the fly  
   * Script to de/compress large files with xz is in repo, can be easily adapted to other compressors (gzip, etc)
3. All: Review layout and get implemented at DKRZ
   * **DONE: extpar-input-data transfered to DKRZ. Works fine now.**

Documentation: 
1. Add explanation of data repository in Extpar manual section 1.1 
2. Add mention of data repository in Extpar code repository README file

## Functional based split of topography generation of GLOBE data

1. Uwe, Jonas: Finalize split by transferring the pre-calculated data (reduced grid) into a file (read/write) to split the application into a pre-processing and remapping part
   * write of reduced grid is done  
   *  read routine for reduced grid done
2. All: Validate  

Documentation
1. Update Extpar manual with description of new topography calculation workflow: Section 2.1, Figures 2-4

## Get a more simple, single Python-script based handling of the trivial interpolation cases 

1. Jonas, Juergen: Pick up the albedo and/or emissivity case for introduction 
   * extpar_alb_to_buffer is ready to review in branch albedo_python in directory src_python.  
   * The requirements are:
      * python3.6  
      * netCDF4  
     All other modules are standards and should be available on all systems. 
2. All: Review
3. All: Roadmap for removing the respective Fortran apps

Documentation:
1. Update README with clearer explanation of python replacement of Fortran.
2. Update README.compile_run with correct dependencies and recommended version for dependencies
3. Update Extpar manual sections 2 and 4
4. Add python/shell/cdo rules to Development guidelines

## mmap based disk-cache to lower memory footprint of consistency check

1. Luis: Implement with cases with traditional and new implementation: 
   * _provided all code up to the extpar programming interface and added to the extpar build process_
   * _wrote python tool replacing the old scheme by a switchable version with the new scheme_
   * _code compiles, logical switch introduced_
2. All: Review and validate functionality and correctness 

Documentation:
1. Update Extpar manual sections 2 and 4

## New building

1. Luis: Contact Sergey for a review and potential implementation (outsourcing): 
   * _Sergey got a tar and is looking into it_
   * _Sergey started the implementation and is half way through_
   * _implementation finished_
   * _adapt option snippets to callable configure wrapper scripts_
   * _another update of install... is required, for installing libcdi_
2. Luis: Provide links to repos Sergey has been transferring: 
   * git@gitlab.dkrz.de:dwd-sw/dwd_icon_tools.git
   * git@gitlab.dkrz.de:icon/icon.git
3. Come back to discussion on Wednesday

## Documentation and reviewing

1. Katie: Update and improve documentation with respect to all new developments
2. Katie: What is the status of a hosting-transfer from github to DKRZ
3. Katie: Gatekeeping  

## Managing Extpar dependencies

1. Katie: Update testsuite to python 3
2. Katie/Jonas: Make install-extpar-swstack work for multiple machines (dependent on build system plans): 
   * _once more: I (Luis) have to update and pass once more a new version** 