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

# kcorqsc.pro (IDL)

1. Evaluates the characteristics of a KCor level 0 FITS file
2. Adds the FITS filename to the appropriate file, depending upon the quality of category
3. All quality file lists are located in 'q' subdirectory

# kcorl1.pro (IDL)

# kcor_nrg.pro (IDL)


1. Creates a NRG GIF file from a KCor level 1 image

# kcor_eod (perl)

# kcorar (perl)

# kcorp.pro (IDL)

# docker_catalog.pro (IDL)

1. Generates catalog files

