1. Jupyter notebook: https://github.com/eddyod/pipeline_utility/blob/master/notebooks/circles_on_premotor.ipynb
1. `convert 164.tif -compress None -crop 2x5-0-0@ +repage +adjoin tile-%d.tif`
1. The layout of the files is shown below.
<pre>
    0,1
    2,3
    4,5
    5,6
    8,9
</pre>
1. Place these files on ratto for dropbox to pick up at: /data2/dklabs_dropbox/UCSD_to_from_CSHL/DK55/164 where DK55 is the name of the brain and 164 is the section number.
1. Get the CSV file from the database or from the portal page: https://activebrainatlas.ucsd.edu/activebrainatlas/admin/neuroglancer/points/ under the 'data' link.