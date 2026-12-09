# Digitization Centre local copy
The Digitization Centre maintains a copy of the digital objects and metadata for all the collections we steward on our internal shared drive. Below is an overview of how these directories must be named and organized. 

## Mandatory structure and naming
Below is the mandatory structure and folder names for digitized collections. Anything that is variable depending on the collection is included in [square brackets]. Note that folders are named entirely in lowercase except for "submissionDocumentation". The files and folders inside the "edited" and "unedited" directories must follow the correct naming conventions and match what is in the metadata.csv file. 

```
[Human-readable name for the collection you are working on]
├─ objects
│   ├─ edited
│   │   ├─ [digital_identifier_001]
│   │   ├─ [digital_identifier_002]
│   │   └─ [digital_identifier_003]
│   └─ unedited
│       ├─ [digital_identifier_001]
│       ├─ [digital_identifier_002]
│       └─ [digital_identifier_003]
└─ metadata
   └─ [everything else, not digital objects]

```
Files may or may not be arranged following this structure prior to the Digital Preservation Assistant's work. Some collections may need to be re-arranged because they are grouped first by digital identifier and then by version. For example:

```
Collection
└─ objects
   ├─ [digital_identifier_001]
   │   ├─ edited
   │   │   └─ [digital_identifier_001].tif
   │   └─ unedited
   │       └─ [digital_identifier_001].tif
   └─ [digital_identifier_002]
       ├─ edited
       │   └─ [digital_identifier_002].tif
       └─ unedited
           └─ [digital_identifier_002].tif
```
The DPA will need to re-arrange these files into the prior directory structure as part of their work and should replace the local copy with the properly arranged version when complete.

# SIP in a single package
This is the file structure that the Digital Preservation Assistant should create within their working copy of a collection. At this point, all quality control should be complete so we have a definitive sense of file sizes and counts to ensure the collection can be ingested into Archivematica as a single package. See this page for more information on dividing collections into packages.

## Mandatory structure and naming
Below is the mandatory structure and folder names for packages. Anything that is variable depending on the collection is included in [square brackets]. Note that folders are named entirely in lowercase except for "submissionDocumentation". The files and folders inside the "edited" and "unedited" directories must follow the correct naming conventions and match what is in the metadata.csv file. 
```
[Human-readable name for the collection you are working on]
├─ objects
│   ├─ edited
│   │   ├─ [digital_identifier_001]
│   │   ├─ [digital_identifier_002]
│   │   └─ [digital_identifier_003]
│   └─ unedited
│       ├─ [digital_identifier_001]
│       ├─ [digital_identifier_002]
│       └─ [digital_identifier_003]
└─ metadata
   ├─ submissionDocumentation
   └─ metadata.csv

```
## Example structure
```
Really-Cool-BC
├─ objects
│   ├─ edited
│   │   ├─coolbc_001
│   │   │   └─coolbc_001.tif
│   │   └─coolbc_002
│   │      ├─coolbc_002_001.tif
│   │      └─coolbc_002_002.tif
│   └─ unedited
│       ├─coolbc_001
│       │   └─coolbc_001.tif
│       └─coolbc_002
│         ├─coolbc_002_001.tif
│         └─coolbc_002_002.tif
└─ metadata
   ├─ submissionDocumentation
   └─ metadata.csv

```
### Key points
Below are some important points shown demonstrated by the example above. 
* Within the "edited" and "unedited" directories, everything should either be in a folder (see Really-Cool-BC_1) or single files. There should not be a mix of folders and files at the same level. [See the page on simple and complex objects](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Simple-vs.-compound-objects) for more information on matching digital representations to intellectual entities. 
* Folders within the "edited" and "unedited" directories must be labeled with the digital identifiers of the entity they correspond to (ex. coolbc_001)

# SIP split into multiple packages
This is the file structure that the Digital Preservation Assistant should create within their working copy of a collection. At this point, all quality control should be complete so we have a definitive sense of file sizes and counts to determine how to divide a collection into packages. See this page for more information on dividing collections into packages.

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

## Example structure
```
Really Cool Things of British Columbia fonds
├─ Really-Cool-BC_1
│   ├─ objects
│   │   ├─ edited
│   │   │   ├─coolbc_001
│   │   │   │   └─coolbc_001.tif
│   │   │   └─coolbc_002
│   │   │      ├─coolbc_002_001.tif
│   │   │      └─coolbc_002_002.tif
│   │   └─ unedited
│   │       ├─coolbc_001
│   │       │   └─coolbc_001.tif
│   │       └─coolbc_002
│   │         ├─coolbc_002_001.tif
│   │         └─coolbc_002_002.tif
│   └─ metadata
│      ├─ submissionDocumentation
│      └─ metadata.csv
├─ Really-Cool-BC_2
│   ├─ objects
│   │   ├─ edited
│   │   │  └─coolbc_003.tif
│   │   └─ unedited
│   │      └─coolbc_003.tif
│   └─ metadata
│      └─ metadata.csv
├─ Really-Cool-BC_3
└─ Really-Cool-BC_4
```
### Key points
Below are some important points shown demonstrated by the example above. 
* The submission documentation should only be included in the first package. This is because the documentation likely pertains to the entire collection, not just the subset of objects in individual packages. There is no need to submit the same files multiple times.
* The metadata.csv file should only include the objects in this package and not any of the other objects. In this example, the file in Really-Cool-BC_1 would only list the metadata objects coolbc_001 and coolbc_002 and nothing for coolbc_003 etc. 
* Within the "edited" and "unedited" directories, everything should either be in a folder (see Really-Cool-BC_1) or single files. There should not be a mix of folders and files at the same level. [See the page on simple and complex objects](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Simple-vs.-compound-objects) for more information on matching digital representations to intellectual entities. 
* Folders within the "edited" and "unedited" directories must be labeled with the digital identifiers of the entity they correspond to (ex. coolbc_001)

# Submission Documentation
The submission documentation folder should contain all metadata created through the process of digitization and digital preservation. Typically, everything that is not a digital object will be uploaded to Archivematica within this folder. This may include: sources of information used to create metadata (ex. biographies, research), contracts or agreements with donors, notes from project meetings, project tracking spreadsheets, reports, specific workflows for digitizing a collection, and other project documents. 
