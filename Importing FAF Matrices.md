## Objective
Import the FAF freight matrices provided with FAF into AequilibraE's matrix format

## Input data
* FAF: https://faf.ornl.gov/fafweb/
* Matrices: https://faf.ornl.gov/fafweb/Data/FAF4.4_HiLoForecasts.zip
* Zones System: http://www.census.gov/econ/cfs/AboutGeographyFiles/CFS_AREA_shapefile_010215.zip
* FAF User Guide: https://faf.ornl.gov/fafweb/data/FAF4%20User%20Guide.pdf

### The code

We import all libraries we will need, including the AequilibraE, after putting it in our Python path 

```python
import sys
# On Linux
# sys.path.append('/home/pedro/.qgis2/python/plugins/AequilibraE')
# On Windows
sys.path.append('C:/Users/Pedro/.qgis2/python/plugins/AequilibraE')

import pandas as pd
import os
from aequilibrae.matrix import AequilibraeMatrix
```

Then we import the code we need 
```python
data_folder = 'Y:/ALL DATA/DATA/Pedro/Professional/Data/USA/FAF/4.4'
data_file = 'FAF4.4_HiLoForecasts.csv'

matrices = pd.read_csv('FAF4.4_HiLoForecasts.csv')

mat_years = [x for x in matrices.columns if 'tons' in x]
print mat_years

for y in mat_years
mat = AequilibraeMatrix()
mat.create_empty()

```


In case you prefer the Jupyter notebook: 