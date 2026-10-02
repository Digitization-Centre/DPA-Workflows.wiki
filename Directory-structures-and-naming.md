# SIP split into multiple packages
This is the file structure that the Digital Preservation Assistant should create within their working copy of a collection. At this point, all quality control should be complete so we have a definitive sense of file sizes and counts to determine how to divide a collection into packages. See this page for more information on dividing collections into packages.

## Example structure
```
Collection
├─ Package_1
│   ├─ objects
│   │   ├─ edited
│   │   │   ├─ID_001
│   │   │   │   └─ID_001.tif
│   │   │   └─ID_002
│   │   │      ├─ID_002_001.tif
│   │   │      └─ID_002_002.tif
│   │   └─ unedited
│   │       ├─ID_001
│   │       │   └─ID_001.tif
│   │       └─ID_002
│   │         ├─ID_002_001.tif
│   │         └─ID_002_002.tif
│   └─ metadata
│      ├─ submissionDocumentation
│      └─ metadata.csv
├─ Package_2
│   ├─ objects
│   │   ├─ edited
│   │   │  └─ID_003.tif
│   │   └─ unedited
│   │      └─ID_003.tif
│   └─ metadata
│      └─ metadata.csv
├─ Package_3
└─ Package_4
```
### Key points
Below are some important points shown demonstrated by the example above. 
* The submission documentation should only be included in the first package. This is because the documentation likely pertains to the entire collection, not just the subset of objects in individual packages. There is no need to submit the same files multiple times.
* The metadata.csv file should only include the objects in this package and not any of the other objects. In this example, the file in Package_1 would only list the metadata objects ID_001 and ID_002 and nothing for ID_003 etc. 
* Within the "edited" and "unedited" directories, everything should either be in a folder (see Package_1) or single files. There should not be a mix of folders and files at the same level. [See the page on simple and complex objects](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Simple-vs.-compound-objects) for more information on matching digital representations to intellectual entities. 
* Folders within the "edited" and "unedited" directories must be labeled with the digital identifiers of the entity they correspond to (ex. ID_001)

## Mandatory structure and naming
Below is the mandatory structure and folder names for packages. Anything that is variable depending on the collection is included in [square brackets]. Note that folders are named entirely in lowercase except for "submissionDocumentation". The files and folders inside the "edited" and "unedited" directories must follow the correct naming conventions and match what is in the metadata.csv file. 

```
[Assign a human-readable name for the collection you are working on]
├─ [Collection name or abbreviation]_1
│   ├─ objects
│   │   ├─ edited
│   │   └─ unedited
│   └─ metadata
│      ├─ submissionDocumentation
│      └─ metadata.csv
├─ [Collection name or abbreviation]_2
│   ├─ objects
│   │   ├─ edited
│   │   └─ unedited
│   └─ metadata
│      └─ metadata.csv
├─ [Collection name or abbreviation]_3
└─ [Collection name or abbreviation]_4
```