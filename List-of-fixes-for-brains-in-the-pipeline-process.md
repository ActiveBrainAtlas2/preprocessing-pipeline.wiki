## List of fixes for brains in the pipeline process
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
1. 119.tif is missing some tissue in the upper part, this is messing up the alignment process. When saving in GIMP, export as, make sure save thumbnail is NOT checked.
1. 191.tif is all bad tissue, cp 190.tif to 191.tif
1. 192 -> 224 need to be rotated 180 degrees
   1. in the full dir:
<pre>
for i in 192.tif 193.tif 194.tif 195.tif 196.tif 197.tif 198.tif 199.tif 2*.tif
do
cp -vf $i ../unflipped/
done
</pre>
   1. in all full, thumbnail, normalized, masks/thumbnail_colored
<code>
for i in 192.tif 193.tif 194.tif 195.tif 196.tif 197.tif 198.tif 199.tif 2*.tif; do convert $i -rotate 180 -compress lzw $i; echo "did $i";done
</code>
