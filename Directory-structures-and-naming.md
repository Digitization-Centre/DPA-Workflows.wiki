# SIP split into multiple packages
```
Collection
├─ Package_1
│   ├─ Objects
│   │   ├─ Edited
│   │   │   ├─ID_001
│   │   │   │   └─ID_001.tif
│   │   │   └─ID_002
│   │   │      ├─ID_002_001.tif
│   │   │      └─ID_002_002.tif
│   │   └─ Unedited
│   │       ├─ID_001
│   │       │   └─ID_001.tif
│   │       └─ID_002
│   │         ├─ID_002_001.tif
│   │         └─ID_002_002.tif
│   └─ Metadata
│      ├─submissionDocumentation
│      └─ metadata.csv
├─ Package_2
│   ├─ Objects
│   │   ├─ Edited
│   │   │  └─ID_003.tif
│   │   └─ Unedited
│   │      └─ID_003.tif
│   └─ Metadata
│      └─ metadata.csv
├─ Package_3
└─ Package_4
```
Key points
* The submission documentation should only be included in the first package. This is because the documentation likely pertains to the entire collection, not just the subset of objects in individual packages. There is no need to submit the same files multiple times.
* The metadata.csv file should only include the objects in this package and not any of the other objects. In this example, the file in Package_1 would only list the metadata objects ID_001 and ID_002 and nothing for ID_003 etc. 
* If one intellectual object (one row of metadata) is represented in multiple image files (ex. front and back of a letter) those files need to be inside a folder labeled with the digital identifier 
