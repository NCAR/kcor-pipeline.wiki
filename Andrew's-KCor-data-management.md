# dokcorl1 (perl)

1. Uncompress FITS files in 'date' directory.
2. Create a list of existing KCor L0 FITS files in the current 'date' director
3. Perform quality assessment, putting category list files in 'q' subdirectory (`kcorqsc.pro`)
4. Perform L1 processing on 'ok' files (`kcorl1.pro`)
5. Move processed L0 files to `level0` subdirectory
6. Compress L1 FITS files
7. Create list of 'ok' full resolution and cropped GIF files and compressed L1 FITS files
8. Copy L1 files to web directories
9. Copy NRGF files to 'fullres' directory
10. When finished, remove `list_l0` (If that file is still there, something didn't finish)


# kcorqsc.pro (IDL)

1. Evaluates the characteristics of a KCor level 0 FITS file
2. Adds the FITS filename to the appropriate file, depending upon the quality of category
3. All quality file lists are located in 'q' subdirectory


# kcorl1.pro (IDL)

1. Accepts a list of KCor level 0 files and creates pseudo-calibration (level 1) FITS files, stored in the raw `level1` subdirectory
2. A normalized, radially-graded filter GIF image (NRGF) is stored in archive `nrgf` directory, at a cadence of 2 minutes


# kcor_nrg.pro (IDL)

1. Creates a NRG GIF file from a KCor level 1 image


# kcor_eod (perl) (can be run stand along)

1. Wait for a T1 log file to appear in 'date' directory, then copy it to the 'level0' subdirectory
2. Check for missing files in 'level0' subdirectory and also verify the file size
3. If validation is successful, execute `scorer` (perl)
4. Create engineering plots (`kcorp.pro`)
5. Create catalog files (`dokcor_catalog.pro` and `kcor_catalog.pro`)


# kcorar (perl) (executed by `kcor_eod`, don't run by itself)

1. Compress the L0 FITS files (gzip)
2. Create a tar file (`YYYYMMDD_kcor_l0.tar`) containing the L0 FITS files and T1 log file
3. Create a tar listing of the contents of the tar file
4. Create a link to the tar file in the HPSS queue directory.


# kcorp.pro (IDL)

1. Creates two plots (GIF) in the 'p' subdirectory: `YYYYMMDD_list_eng.gif` and `YYYYMMDD_list_foc.gif`


# docker_catalog.pro (IDL)

1. Generates catalog files


If processing doesn't finish, e.g. processing server dies, you may not get an email. If you don't get an email, check to see if something failed.