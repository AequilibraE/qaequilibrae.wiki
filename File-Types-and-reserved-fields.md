As all commercial packages for transportation modelling, AequilibraE also has a series of file types that are specific for it. Below you will find a quick explanation of what these data types.

1 *.AEG (Graph file)
  - Python dictionary pickled to disk
  - Contains all members of the Graph object

2 *.AEP (Path file)
  - [Memory Mapped NumPy array](https://docs.scipy.org/doc/numpy/reference/generated/numpy.memmap.html)
  - Three dimensional array: (Zone of origin, Node ID, [predecessor, connector Link])

3 *.AEM (Matrix file)
  - [Memory Mapped NumPy array](https://docs.scipy.org/doc/numpy/reference/generated/numpy.memmap.html)
  - Three dimensional array: (Zone of origin, Zone of Destination, Query ID)
  - Used in several instances, such as select link analysis, demand, etc.

4 *.AED (Data dictionary)
  - Text file with the dimensions of files saved as memory mapped Numpy arrays.  This is the case for *.AEP and *.AES files, that cannot be loaded as simple Numpy arrays pickled to disk. This file type will also be created for all future binary data saved to disk

5 *.AEQ - Query file
  - This is simple text file 