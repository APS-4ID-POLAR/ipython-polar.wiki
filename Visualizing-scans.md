## SPEC file
To facilitate data visualization at the beamline. At the end of each scan (**not during!**), the data is automatically added to a SPEC-format file that can be loaded in [pymca](http://pymca.sourceforge.net/). Note that this file will contain only the "primary" stream data, without any metadata. This is done using the `apstools` [SpecWritterCallback](https://github.com/BCDA-APS/apstools/blob/6433db2451d9dae994fd9e3663663f7f5082b0c6/apstools/filewriters.py#L132). The default file name contains the date and time that is was created (for instance "20201207-094603.dat"), a new specfile can be created using `newSpecFile('file_name')`.

## Accessing database
In our beamline the whole database is accessible in python using the `db` variable. There are various available options to search and retrieved data from the database. This [walkthrough](https://blueskyproject.io/databroker/v2/user/index.html) will give you an overview (note that our `db` is equivalent to the `raw` in the walkthrough). 

The database contains every scan done at 4-ID-D, with scan being identified by a unique `uid`. The scan metadata also includes a `scan_id`, which is not a unique number, but that is automatically increased when a new scan is performed. The idea is that a user can reset the `scan_id` in the beginning of their experiment, and then use it as an identified. Both `uid` and `scan_id` can be used to retrieve scans, but notice that using `scan_id` retrieves only the last scan with that number. For example:
```python
In [1]: # Run some scan that has scan_id = 10, and uid = 57a00d62
In [2]: scan_1 = db[10]
In [3]: scan_2 = db[57a00d62]
In [4]: scan_1 == scan_2 # these are the same!
True
In [5]: RE.md['scan_id'] = 10 # next scan was supposed to be 11, but I changed it to 10
In [6]: # Run some scan that has uid = 184be383, scan_id = 10 because we reset it.
In [7]: scan_1 = db[10]
In [8]: scan_2 = db[184be383]
In [9]: scan_1 == scan_2 # these are NOT the same!
False
```

### polartools
The [polartools](https://polartools.readthedocs.io/en/latest/) package is aimed at helping data loading and analysis. Some particularly helpful functions to search and load data in python (see links for more details):

`polartools.load_data.run_v2_query` ([link](https://polartools.readthedocs.io/en/latest/API.html#polartools.load_data.run_v2_query)) \
`polartools.load_data.load_table` ([link](https://polartools.readthedocs.io/en/latest/API.html#polartools.load_data.load_table))\
`polartools.load_data.load_scan` ([link](https://polartools.readthedocs.io/en/latest/API.html#polartools.load_data.load_scan)) \
`polartools.load_data.load_xanes` ([link](https://polartools.readthedocs.io/en/latest/API.html#polartools.load_data.load_xanes)) \
`polartools.load_data.load_xmcd` ([link](https://polartools.readthedocs.io/en/latest/API.html#polartools.load_data.load_xmcd))

Example:
```
In [1]: from polartools.load_data import load_table, load_scan

In [2]: table = load_table(1167, db)

In [3]: table
Out[4]: 
              vortex_total_corrected  vortex_Ch1_rois_roi01_total_rbv  ...  scalerd_time  undulator_downstream_energy
time                                                                   ...                                           
1.611796e+09                6.000124                              0.0  ...           0.5                     11.85285
1.611796e+09                6.000107                              0.0  ...           0.5                     11.85285
1.611796e+09                2.000043                              0.0  ...           0.5                     11.85285
1.611796e+09                4.000083                              0.0  ...           0.5                     11.85285
1.611796e+09                5.000104                              0.0  ...           0.5                     11.85285
1.611796e+09                4.000083                              0.0  ...           0.5                     11.85285
1.611796e+09                7.000148                              0.0  ...           0.5                     11.85285
1.611796e+09                3.000065                              0.0  ...           0.5                     11.85285
1.611796e+09                8.000167                              0.0  ...           0.5                     11.85285
1.611796e+09                7.000151                              0.0  ...           0.5                     11.85285

[10 rows x 56 columns]

In [5]: x, y = load_scan(db, 1167, 'undulator_downstream_energy', ['vortex_total_corrected'])

In [6]: x
Out[6]: 
array([11.85284996, 11.85284996, 11.85284996, 11.85284996, 11.85284996,
       11.85284996, 11.85284996, 11.85284996, 11.85284996, 11.85284996])

In [7]: y
Out[7]: 
array([6.00012423, 6.00010655, 2.00004298, 4.0000826 , 5.00010363,
       4.0000828 , 7.00014753, 3.00006533, 8.00016663, 7.00015103])
```
