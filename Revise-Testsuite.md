# Testsuite

### clm
   - 12km_globe [CLM]

### dwd
   - icon_d2 [I2]
   - icon_ecci [IE]

### ecmwf
   - corine_icon [CIL]

### mch
   - c1_aster [C1]
   - c7_globe [C7]

### mpim
   - icon_r2b4 [IR2B4]

### intel
   - I2
   - C1, C7
   - IR2B4

## Albedo

### ialb_type == 1 (total albedo)
I2
C1, C7
IR2B4

### ialb_type == 2 (soil albedo)
CLM
IE
### ialb_type == 3 (as 1, but w/o NI and UV)
CIL

## Aerosol

### iaot_type == 1 (Tegen)
I2,
C1, C7
IR2B4

### iaot_type == 2 (AeroCom)
CLM

### iaot_type == 3 (MACC-II)
IE
CIL (processed datased)

### iaot_type == 4 (MACv)
-

### iaot_type == 5 (CAMS)
-


