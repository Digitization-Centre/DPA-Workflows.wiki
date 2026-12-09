This page will serve as a general reference and introduction for the DPA when uploading objects or updating metadata in DSpace, but will not provide a thorough overview of the workflows as these documents exist elsewhere.

You will need to reference the following workflows:

### Metadata Preparation for DSpace
This document gives an overview of the columns required for **updating metadata and uploading items** to DSpace. These columns communicate to DSpace what type of item is being described (Exhibit/a collection, Compound Item, Content Resource/a file/a page). These columns will vary depending on whether you are updating metadata, uploading items, or uploading items with page-level metadata etc. For more information on editing and creating metadata, view the [quality control on metadata workflow](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Quality-Control-on-Metadata).

### Updating Metadata in DSpace
This workflow covers how to update single items in DSpace or update multiple items in CSV uploads. The DPA will almost always be updating multiple items (often all items) via the CSV upload option. The document covers the upload process in DSpace. For more information on editing and creating metadata, view the [quality control on metadata workflow](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Quality-Control-on-Metadata) and the Metadata Preparation for DSpace workflow described above.

### Withdraw
This document lists the procedure for deleting items from DSpace. In order to delete an existing item, you first need to withdraw it and then wait for Open Collections to register the change. Once the item is no longer in Open Collections, you may expunge (delete) the item from DSpace. Note that you need to change the status of both the items (Compound Item) and files/pages (Content Resource) associated with the item.

**Note: record the DOIs for all objects withdrawn and later expunged from DSpace so they can be decommissioned. You should also create a note somewhere in your documentation that items were deleted, why, and what they were (if applicable).**

### Batch Uploads in DSpace
This workflow describes the process in DSpace for uploading new items. This includes the quality control measures needed to ensure uploads are successful.

**Note: whenever you update metadata or upload new objects, save a copy of the log to include in the submission documentation.**

## DPA Tips and Tricks for Spreadsheet Preparation
Here I will list a few tips for preparing the CSVs when updating metadata or uploading items to DSpace. This will only pertain to the columns that communicate to DSpace what the items are and where files are located on the server—ie not the metadata.

### UUIDs
When updating metadata, you will need to include the UUIDs for each item. Likewise, when uploading new items to an existing exhibit, you need to include the UUID for the exhibit.

An easy way to get one UUID (for an exhibit for example) is to go to the exhibit's page in DSpace and grab it from the URL. For example, when I view the collection I am working on this is the URL:

```
https://ubc-dams.atmire.us/entities/exhibit/3f76b4c9-9ec5-40f7-9766-0f9e3e16c496
```

The UUID for the collection, then, is 3f76b4c9-9ec5-40f7-9766-0f9e3e16c496

When you need the UUIDs for items, export the metadata from DSpace and copy them from the column "id". View [this page](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Exporting-Item-Metadata) for more details.


### File Paths
When uploading items, you will need to include the pathway to the corresponding files. If you are only uploading item-level metadata (this will be most of the time), you will give the path for the corresponding item folder within the objects/edited directory. This will go in the column "content".

A quick way to copy file paths on a Mac is

```
Command+Option+C
```

The file paths should begin with either /Active/ /Complete/ or /Inactive/ depending on the location of your collection. This means you'll need to delete the preceding folders using "Find and Replace" once all pathways are copied into the spreadsheet. You also will need to delete the apostrophe ' at the end of each pathway.

### Page-level/Many File Paths
Sometimes you will need to upload page-level metadata. If so, you need to give the pathway for each individual file rather than the item-folder. Note that these paths go in a different column, "dc.identifier.project_filepath" To speed up the process, there is a python script that will create a CSV with the pathways for every file, as well as the file name (for easier reference). This script will skip the folder pathways and will only list the individual files.

Before you run this script, you need to edit the python file each time. There are two variables at the top of the script that you need to define/change each time.

| Variable Name | Description | Syntax | Example |
| --- | --- | --- | --- |
| ROOT_DIRECTORY | The full file pathway to the edited folder within the collection you are working on | The pathway must always begin with the r"/ and end with " so never delete the r or the quotation marks | r"/Volumes/LBRY-DATA/DC/Collections/Inactive/Really Cool BC/objects/edited/"|
| CSV_OUTPUT_PATH | The full path to the location where you want the script to create the CSV, including the name of the CSV | Same as above AND make sure you include the extension .csv | r"/Users/dpa/Desktop/coolbc_pathways.csv" |

```python
import os
import csv

# root_directory should be the edited folder within the collection you are working on. For the csv_output_path make sure to have the full path and the file name with the extension.
ROOT_DIRECTORY = r"full/path/objects/edited"
CSV_OUTPUT_PATH = r"full/path/pathways.csv"


def build_file_dictionary(root_directory):

    file_dict = {}

    for current_path, _, files in os.walk(root_directory):
        for filename in files:
            full_path = os.path.abspath(
                os.path.join(current_path, filename)
            )
            file_dict[full_path] = filename

    return file_dict

# Creates or overwrites the CSV defined above

def write_csv(file_dict, csv_path):
    with open(csv_path, "w", newline="", encoding="utf-8") as csvfile:
        writer = csv.writer(csvfile)
        writer.writerow(["Full Path", "File Name"])
        for full_path, filename in file_dict.items():
            writer.writerow([full_path, filename])


def main():
    if not os.path.isdir(ROOT_DIRECTORY):
        raise ValueError(
            f"'{ROOT_DIRECTORY}' is not a valid directory."
        )

    file_dict = build_file_dictionary(ROOT_DIRECTORY)
    write_csv(file_dict, CSV_OUTPUT_PATH)

    print(
        f"Successfully wrote {len(file_dict)} file entries "
        f"to '{CSV_OUTPUT_PATH}'."
    )


if __name__ == "__main__":
    main()
```  


