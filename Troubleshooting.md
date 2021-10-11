# Common problems and their solutions
1. When running create_meta.py, the bioformats package complains about missing OMEXML, make sure these packages are at these versions as of July 2021:
    1. Python 3.6.9 on Ubuntu 18.04
        1. bioformats==0.1.15
        1. python-bioformats==4.0.3
        1. numpy==1.19.3
        1. python-javabridge==4.0.2
    1. Python 3.8.10 on Ubuntu 20.04
        1. bioformats==0.1.15
        1. python-bioformats==4.0.5
        1. numpy==1.21.0
        1. python-javabridge==4.0.3
        1. igneous-pipeline==0.8.2 (as of Oct 2021)
1. NOTE! numpy==1.21.0 does not work with the earlier versions of igneous-pipeline. (below 0.1.0)