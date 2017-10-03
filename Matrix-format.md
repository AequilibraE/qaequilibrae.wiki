# General info
The AequilibraE data format is a simple disk-based binary file with a very simple structure, which can be read by any software that knows its structure. It is recommended, however, that the matrix is read through the AequilibraE API.

# Features
The first version of the matrix will be released with AequilibraE 0.4, and has the following features:
* Version number 1
* Matrix dimension of up to 4,294,967,295 zones
* Up to 255 matrix cores per matrix file
* Matrix names with up to 50 characters
* Up to 255 different indices per matrix file
* Index names with up to 20 characters
* Single data-type allowed for each matrix (Integers 8, 16, 32 and 64 bits, and floats 16, 32 and 64 bits)
* Convention for empty values

The following features will be coming to future versions of the matrix:
* Compressed row format (CSR)
* Compressing and decompressing matrix files
* On-memory temporary matrix

# Specification 

The data specification can be found on the source code (aequilibrae_matrix.py), but its current version can be found here:

What | Size | Shape | Offset
--- | :---: | :---: | ---:
Version | uint8 | 1 | 0
Compress flag | uint8 | 1 | 1
Number of cells on a compressed matrix  | uint64 | 1 | 2
Number of zones | uint32 | 1 | 10
Number of matrix cores | uint8 | 1 | 14
Number of indices | uint8 | 1 | 15
Data Type | uint8 | 1 | 16
Data size | uint8 | 1 | 17
Matrix names | S50 | cores | 18
index names | S20 | indices | 18+(cores    * 50)
indices| uint64 | zones x indices | 18+(cores    * 50)+(indices    * 20)
matrix | user-defined | zones x zones x cores | 18+(cores    * 50)+(indices    * 20)+(indices    * zones    * 8)

Data types can be: 0 for Integers, 1 for float. New data types might be available in the future

# Empty cells
The convention for empty cells is critical for the appropriate use of this format.
The consideration of empty values varies between integer and float matrix types due to features existing in [NumPy](http://www.numpy.org/). The values used for each data type are the following:
* Float matrices: Empty cells are represented as **np.nan**
* Integer matrices, empty values are represented as the minimum value that such datatype can take. [NumPy data types](https://docs.scipy.org/doc/numpy-1.13.0/user/basics.types.html)

PS - The maximum dimensions of the matrix can be changed in the future, but the existing limits are less limiting than the computer hardware currently available 
