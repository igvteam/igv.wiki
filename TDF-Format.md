## General layout  
Header  
Tiles  
Datasets  
Groups  
Master Index  


## Header

Field | Description | Type | Value
------|-------------|------|------
magic | TDF magic number | int | TDF\0
version | format version number | int
indexPosition | file position of index section | int
indexSize | size in bytes of index section | int
headerSize | size in bytes of the remainder of the header section | int
nWindowFunctions | number of window functions | int
 | **_List of window functions (n = nWindowFunctions)_** |
windowFunction | window function name | string | mean median min max percentile2 percentile10 percentile90 percentile98 stddev count density
 | **_End list of window functions_**|
trackType |  | string
trackLine | UCSC style track line | string
nTracks | number of tracks | int
 | **_List of track names (n = nTracks)_** |
trackName | name of track | string
 | **_End list of track names_** |
genomeId | genome identifier (e.g. hg19) | string
flags | Flags | int

    FixedTile
    ---------
    Type
    # Positions
    Start location
    Span
    Data

    Features
    ---------
    magic number    (32 bit int)  <= 'F','E', 'A', 'T'
    format          (string)  <= bed, gff, other
    [chr             (string)
     start           (int)
     rest of record  (string)]

    FeatureIndex
    ------------
    

## Dataset

A dataset is a container for tiles of data at a given zoom level.  Tiles are referenced by file position.  

Field | Description | Type | Value
------|-------------|------|------
nAttributes | Number or attributes | int
 | **_List of attributes (n=nAttributes)_** |
key | Attribute key | string
value | Attribute value | string
 | **_End list of attributes_**
dataType | Data type | BYTE SHORT INT FLOAT DOUBLE STRING
tileWidth | Width of each tile in base pairs | float
nTiles | Number of tiles | int
 | **_List of tile entries (n=nTiles)_** |
position | File position for start of tile | long
size | Size of tile in bytes | int
 | **_End list of tile entries_** |

## Group

A Group is a container of key-value pairs, essentially a dictionary.  A TDF file can in theory have an arbitrary number of groups referenced from the group index. In practice only a single group, the "root group" with name "/",  has been used.  The root group contains meta-data for the file contents, such as chromosome names and window functions used for zoom summary data.

Field | Description | Type | Value
------|-------------|------|------
nAttributes | Number or attributes | int
 | **_List of attributes (n=nAttributes)_** |
key | Attribute key | string
value | Attribute value | string
 | **_End list of attributes_**

## Master Index

Field | Description | Type | Value
------|-------------|------|------
nDatasets | Number of datasets | int
 | **_List of datasets (n=nDatasets)_** |
name | dataset name | string
position | dataset file position | long
nBytes | size of dataset in bytes | int
 | **_End list of datasets_** |
nGroups | Number of groups | int
 | **_List of groups (n=nGroups)_** |
name | name of group | string
position | file position of group | int
nBytes | size of group in bytes | int
 | **_End list of groups_** | 
