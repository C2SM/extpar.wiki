# The week planned

Participants: Katie (ETHZ), Jonas (ETHZ), Juergen (DWD), Uwe (MPIM), Luis (MPIM)

_Next meeting: March 31st, 2020 - 9:30_

**Remember to branch of develop!**

## git-lfs for input data

1. Luis: Contact DKRZ about the howto taking into account the 2.5 TB space requirement 
2. Jonas, Juergen: work on the directory hierarchy/layout, ASTER data need to be compressed/decompressed on the fly
3. All: Review layout and get implemented at DKRZ

## Functional based split of topography generation of GLOBE data

1. Uwe, Jonas: Finalize split by transferring the pre-calculated data (reduced grid) into a file (read/write) to split the application into a pre-processing and remapping part
2. All: Validate  

## Get a more simple, single Python-script based handling of the trivial interpolation cases 

1. Jonas, Juergen: Pick up the albedo and/or emissivity case for introduction
2. All: Review
3. All: Roadmap for removing the respective Fortran apps

## mmap based disk-cache to lower memory footprint of consistency check

1. Luis: Implement with cases with traditional and new implementation
2. All: Review and validate functionality and correctness 

## New building

1. Luis: Contact Sergey for a review and potential implementation (outsourcing)
2. Luis: Provide links to repos Sergey has been transferring: git@gitlab.dkrz.de:dwd-sw/dwd_icon_tools.git, git@gitlab.dkrz.de:icon/icon.git
3. Come back to discussion of Wednesday

## Documentation and reviewing

1. Katie: Update and improve documentation with respect to all new developments
2. Katie: What is the status of a hosting-transfer from github to DKRZ
3. Katie: Gatekeeping  