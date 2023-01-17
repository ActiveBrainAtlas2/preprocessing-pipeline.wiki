## List of fixes for brains in the pipeline process
# TIF files that the aicsimageio library had trouble extracting
1. DK52
    1. CH2/340.tif DK52_slide086_2020_03_02_8260_S2_C2.tif - worked, just needed to be redone
# DK52
1. RFP (Channel 2) has a list of wrong slides
1. Need to:
   1. Backup V2 of elastix transformation on Basalis
   1. Delete V2 of elastix transformation in DB
   1. Redo elastix transformation on original image stack to get original transformations
   1. Create new neuroglancer version with CH1 and see how it compares to the original version.
# DK79
1. 006.tif has the cerebellum truncated needs to be replaced with 005.tif, cp -vf 005.tif 006.tif for all channels.
# DK78
1. 114.tif is pretty lousy and screws up the alignment.
1. 181.tif is no good. I tried all the steps below, but it is no good. I am copying 182.tif to 181.tif
1. File 181.tif got lopped off near the middle of the brain near the cerebellum. Some space needs to be added to the bottom
1. Edit 181.tif -> /net/birdstore/Active_Atlas_Data/data_root/pipeline_data/DK78/tif/DK78_slide053_2022_05_25_axion2_S2_C1.tif
1. Find a good size between 180 and 182 for the height as 181 needs to be taller.
<pre>
identify DK78_slide053_2022_05_25_axion2_S1_C1.tif DK78_slide053_2022_05_25_axion2_S3_C1.tif
DK78_slide053_2022_05_25_axion2_S1_C1.tif TIFF64 29573x53436 29573x53436+0+0 16-bit Grayscale Gray 2.68423GiB 0.000u 0:00.000
DK78_slide053_2022_05_25_axion2_S3_C1.tif TIFF64 29575x57109 29575x57109+0+0 16-bit Grayscale Gray 2.68576GiB 0.000u 0:00.000
</pre>
1. That convert operation needs to be done on all 3 channels.
1. convert DK78_slide053_2022_05_25_axion2_S2_C1.tif -background black -gravity North -extent 27730x56000  tiff64:181.out.tif
1. rm all but symbolic link to the full res version: find . -name 181.tif -exec rm -vi {} \;

# DK37
1. There is a big shift between 232 and 232. 232.tif needs to be pushed down
    1. get size of preceding image with: `identify 231.tif` is 27885x50024+0+0 16-bit Grayscale Gray
    1. push tissue down the image with: `convert 232.tif -background black -gravity South -extent 27885x50024 tiff64:232.out.tif`
    1. mv preps/full/232.tif to someplace in your home directory
    1. delete existing 232.tif from the DK37/preps/* directories
    1. mv preps/full/232.out.tif to preps/full/232.tif
    1. delete the entries in the elastix_transformation and file_log tables.
    1. rerun the pipeline 

# DK61
1. 226 needs fixing. Do this: 
    1. make a backup of CH1/full/226.tif
    1. get size of preceding image with: `identify 225.tif`
    1. push tissue down the image with: `convert 226.tif -background black -gravity South -extent 33456x70403 tiff64:226.out.tif`
    1. delete existing 226.tif in CH1/thumbnail/ and CH1/normalized and CH1/thumnail_cleaned and CH1/thumbnail_aligned
    1. create new thumbnail with `convert 226.out.tif -resize 3.125% -compress lzw ../thumbnail/226.tif`
    1. `rm CH1/full/226.out.tif`
    1. recreated the normalized and masks and cleaned files. 
    1. rm the 2 elastix directories 227_to_226 and 226_to_225
    1. rerun create_elastix and create_alignment. The results should be good. Once they are good, repeat the above process with CH2 and CH3
# DK63
## deletion and padding - done on CH1,2
1. Copy 012.tif (DK63_slide008_2021_07_06_11465_S1_C1.tif) to 011.tif  (DK63_slide007_2021_07_05_11448_S4_C1.tif)
1. copy 225.tif (DK63_slide066_2021_07_03_11384_S2_C1.tif) to 224.tif (DK63_slide066_2021_07_03_11384_S1_C1.tif) 
1. copy 235.tif (DK63_slide068_2021_07_03_11382_S4_C1.tif) to 236.tif  (DK63_slide069_2021_07_04_11387_S1_C1.tif)
1. copy 238.tif (DK63_slide069_2021_07_04_11387_S3_C1.tif) to 239.tif (DK63_slide069_2021_07_04_11387_S4_C1.tif) 
1. Copy 442.tif (DK63_slide118_2021_07_06_11482_S3_C1.tif) to 443.tif  (DK63_slide118_2021_07_06_11482_S4_C1.tif)
1. copy 445.tif (DK63_slide119_2021_07_06_11483_S1_C1.tif) to 444.tif (DK63_slide118_2021_07_06_11482_S5_C1.tif).

## mask cleaning
1. Alignment problem between 223 and 224, 223 is pretty awful, 
1. Alignment problem between 35 and 36
1. Clean dot on 103 upper left - done
1. Clean dot on 223 lower left - done
1. Clean dot on 357 top right - can't get to it.
1. Clean dot on 360 lower right - done
1. Clean white arc on 438 upper right - done

# DK73
1. Note: When saving in GIMP, export as, make sure 
save thumbnail is NOT checked. Exporting in GIMP kept failing, I had to save the file with scipy io.imsave
1. The following sections are missing tissue near the dorsal portion of the brain
1. 055.tif 
1. 073.tif 
1. 074.tif 
1. 075.tif 
1. 079.tif 
1. 080.tif 
1. 081.tif 
1. 083.tif 
1. 087.tif 
1. 091.tif 
1. 099.tif 
1. 103.tif
1. 107.tif
1. 111.tif
1. 115.tif
1. 116.tif
1. 117.tif
1. 118.tif
1. 119.tif
1. 120.tif 
1. 123.tif
1. 120 is useless, copy 121 to 120