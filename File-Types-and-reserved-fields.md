As all commercial packages for transportation modelling, AequilibraE also has a series of file types that are specific for it. Below you will find a quick explanation of what these data types.

1 *.AEG - Graph file

2 *.AEP - Path file

3 *.AES - Select link analysis

4 *.AED - Data dictionary
  - Text file with the dimensions of files saved as memory mapped Numpy arrays.  This is the case for *.AEP and *.AES files, that cannot be loaded as simple Numpy arrays pickled to disk. This file type will also be created for all future binary data saved to disk

5 *.AEQ - Query file
  - This is simple text file 