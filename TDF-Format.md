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
version | Format version number | int
indexPosition | file position of index section | int
indexSize | size in bytes of index section | int
headerSize | size in bytes of the remainder of the header section | int
nWindowFunctions | number of window functions | int
 | _List of window functions (n = nWindowFunctions)_ |
windowFunction | window function name | string | mean median min max percentile2 percentile10 percentile90 percentile98 stddev count density
 | _End list of window functions_ |
trackType |  | string
trackLine | UCSC style track line | string
nTracks | Number of tracks | int
 | _List of track names (n = nTracks)_ |
trackName | Name of track | string
 | _End list of track names_ |
genomeId | Genome identifier (e.g. hg19) | string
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
    

    Dataset
    -------
    # attributes
    [attribute key (string)
     attribute value (string]
    data type
    tile width
    # tiles
    [tile position
     tile size (bytes)]  <= THIS IS NOT NECCESSARY

    Group
    ------
    # attributes
    [attribute key (string)
     attribute value (string]

## Master Index

Field | Description | Type | Value
------|-------------|------|------
nDatasets | Number of datasets | int
 | _List of datasets (n=nDatasets)_ |
name | dataset name | string
position | dataset file position | long

    # datasets
    [dataset name (string)
     position (long)
     size in bytes (int)]   
    # groups
    [group name
     position (long)
     size in bytes (int)]  




