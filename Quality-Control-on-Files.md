The first stage of both the new projects and legacy workflows is reviewing the quality of files and making sure the collection is complete. Generally the DPA should review the following things:

* Are files organized properly? See [here](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Directory-structures-and-naming) for more detail. Particularly, is there a separate edited and unedited folder with the objects inside? Are all objects either in subfolders [(compound objects)](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Simple-vs.-compound-objects) or are files directly inside the edited/unedited folders [(simple objects)](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Simple-vs.-compound-objects)?
* Do the number of files in the edited and unedited folders match? For legacy projects, do these numbers match the number of "pages" in DSpace?
* Are there any quality issues with the images such as poor resolution, edited, or file deterioration? 
* For legacy projects, are there any inconsistencies between the local copy of the files and those uploaded in DSpace? For example, are they the same files?

You may also notice other inconsistencies or quality control issues while reviewing files. 

To make this process easier and faster, we have a handful of tools and workflows to help the DPA gather information about the files in a collection without needing to open every folder, count files, and review specs. These steps will also help the DPA create the [project tracking spreadsheet](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Documentation#project-tracking-spreadsheet)

# Counting files in edited and unedited folders

Please note, this step will only work if the collection is organized into edited and unedited folders with subfolders within them. For example:

```
objects
├─ edited
│  ├─ ID_001
│  │  ├─ ID_001_001.tif
│  │  └─ ID_001_002.tif
│  ├─ ID_002
│  └─ ID_003
└─ unedited
   ├─ ID_001
   │  ├─ ID_001_001.tif
   │  └─ ID_001_002.tif
   ├─ ID_002
   └─ ID_003
```
If all of the objects in your collection are simple objects, you can view the number of items in the bottom of the window on finder when you double click into the edited/unedited folder. If you have a mix of simple and compound objects where some are not yet in folders, organize all objects into folders before running this step.

## Overview

This step in the workflow uses a python script to create a csv file with the name of each folder (digital identifiers) and the number of files within each folder for both the edited and unedited directories. 

The output will look something like this:

| Edited_Folder | Edited_File_Count | Unedited_Folder | Unedited_File_Count |
| --- | --- | --- | --- |
| ID_001 | 3 | ID_001 | 3 |
| ID_002 | 4 | ID_002 | 5 |
| ID_003 | 56 | ID_003 | 56 |
| ID_004 | 2 | ID_005 | 4 |
| ID_005 | 4 | | |

We can spot a few inconsistencies we'll want to investigate from looking at this output. For object ID_002, there is one more unedited file than edited. Object ID_003 has far more files than all the others-we should find out way to make sure it wasn't a mistake. There is no folder of unedited files for object ID_004. You'll also notice, this means that object ID_005 is moved up a row because there was no folder named ID_004.

The python script operates by creating a dictionary {key: value} with the name of each folder within "edited" or "unedited" and the number of files within that folder. For example {ID:001: 3, ID_002: 4, ID_003: 56, ID_004:2, ID_005:4}. There is no logic built into the script to match folder names between the edited and unedited folders. The two edited columns and two unedited columns may not match in terms of what object they refer to, because of this.

## Input requirements

Before you run the python script, you must edit it with the following information 

| Variable name in script | What to add | 
| --- | --- |
| BASE_DIR_1 | The full path for the edited folder beginning with r" and ending with " |
| BASE_DIR_2 | The full path for the unedited folder beginning with r" and ending with " |
| OUTPUT_CSV | The full path of the location where you want python to make the output csv AND the name for the file with the extension appended |
| DIR1_FOLDER_COLUMN | The name of the column with folder names within edited ex. Edited_Folder |
| DIR1_COUNT_COLUMN | The name of the column with file counts within edited ex. Edited_File_Count |
| DIR2_FOLDER_COLUMN | The name of the column with folder names within unedited ex. Unedited_Folder |
| DIR2_COUNT_COLUMN | The name of the column with file counts within edited ex. Unedited_File_Count |

## Python script

```python 
import os
import csv

# ==========================================================
# Enter information in this section before running each time
# ==========================================================

# First base directory ex. edited folder
BASE_DIR_1 = r"/path/to/base_directory_1"

# Second base directory ex. unedited folder
BASE_DIR_2 = r"/path/to/base_directory_2"

# Give the path where you want the output csv and then add / and the name you want for the file with the extension .csv 
OUTPUT_CSV = r"/path/to/output/folder/folder_file_counts.csv"

# Column names
DIR1_FOLDER_COLUMN = "Edited_Folder"
DIR1_COUNT_COLUMN = "Edited_File_Count"
DIR2_FOLDER_COLUMN = "Unedited_Folder"
DIR2_COUNT_COLUMN = "Unedited_File_Count"

# ==========================================================
# Function that creates a dictionary (folder name, file count)
# ==========================================================

def get_folder_file_counts(base_dir):
    """
    Creates a dictionary where:
        key = immediate subfolder name
        value = number of files directly inside that subfolder
    """
    folder_counts = {}

    for item in sorted(os.listdir(base_dir)):
        folder_path = os.path.join(base_dir, item)

        if os.path.isdir(folder_path):
            file_count = sum(
                1
                for entry in os.scandir(folder_path)
                if entry.is_file()
            )

            folder_counts[item] = file_count

    return folder_counts


# ==========================================================
# Creates dictionaries and then output csv
# ==========================================================

dict1 = get_folder_file_counts(BASE_DIR_1)
dict2 = get_folder_file_counts(BASE_DIR_2)

# Determine number of rows needed
max_rows = max(len(dict1), len(dict2))

dict1_items = list(dict1.items())
dict2_items = list(dict2.items())

# Create output directory if it does not exist
os.makedirs(os.path.dirname(OUTPUT_CSV), exist_ok=True)

# Always create a new file (overwrite if it already exists)
with open(OUTPUT_CSV, "w", newline="", encoding="utf-8") as csvfile:
    writer = csv.writer(csvfile)

    # Header row with names specified/defined in line 17
    writer.writerow([
        DIR1_FOLDER_COLUMN,
        DIR1_COUNT_COLUMN,
        DIR2_FOLDER_COLUMN,
        DIR2_COUNT_COLUMN
    ])

    # Write the dictionary values and keys into the csv
    for i in range(max_rows):
        if i < len(dict1_items):
            dir1_folder, dir1_count = dict1_items[i]
        else:
            dir1_folder, dir1_count = "", ""

        if i < len(dict2_items):
            dir2_folder, dir2_count = dict2_items[i]
        else:
            dir2_folder, dir2_count = "", ""

        writer.writerow([
            dir1_folder,
            dir1_count,
            dir2_folder,
            dir2_count
        ])

print(f"CSV created successfully: {OUTPUT_CSV}")
```

# Getting page counts from DSpace

When working with compound items composed of many files (ex. a book with 200 pages online and therefore 200 raw tif files) it can be really time intensive to click into every DSpace item to determine if the number of pages online matches the number of files on local servers. This workflow will help you automate that process so you can ensure that the digital objects are fully uploaded in DSpace and that we have all the raw files locally to ingest into archivematica. 

## Step 1: Export metadata from DSpace

Login to DSpace, navigate to the collection you are working on by going to "exhibits" and searching by collection name. Select the collection so the search results are now displaying every item. 

If you are logged in, there should be an "Export" button at the top right. Select "Export results as CSV".

## Step 2: Transform metadata with OpenRefine

Open OpenRefine and create a new project with the exported CSV. Always look over the preview to make sure that it's reading the file correctly, but the default settings should work. When it looks correct click "Create Project".

Scroll all the way to the right until you navigate to the column relation.resourceOfItem. This column contains an alphanumeric string value for each page/file of a compound item separated by double pipes ("||"). We can therefore use a function to count the number of values in each cell since we know the delimiter and output that number into a new column of "page_count".

### Option A: Use the JSON operation history

To generate page counts, navigate to "Apply" in the left sidebar and paste the text below into the text box.

```
[
  {
    "op": "core/column-addition",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "baseColumnName": "relation.resourceOfItem",
    "expression": "grel:value.split(\"||\").length()",
    "onError": "set-to-blank",
    "newColumnName": "page_count",
    "columnInsertIndex": 34,
    "description": "Create column page_count at index 34 based on column relation.resourceOfItem using expression grel:value.split(\"||\").length()"
  }
]
```
Click "Next" and then make sure that the correct required column appears (relation.resourceOfItem) then name the new column. Click "Run operations".

### Option B: Manually perform operations

Alternatively, scroll to the right until you reach the column "relation.resourceOfItem" and click the dropdown arrow next to the column name. Select "Edit column" then "Add column based on this column" and a pop up window should appear. In the expression box replace "value" with the following:

``` 
value.split("||").length()
```
Look at the preview and if it doesn't look correct, ensure that the Language is set to GREL. Name the new column and then click "Ok".

## Step 3: Export enhanced metadata

Once you have added the page counts, go to "Export" in the top right and select "Excel 2007+ (.xlsx)". If you export to a CSV there may be errors when you reopen it because some fields in DSpace use semicolons, which may be mistaken for delimiters. 

# Create project tracking spreadsheet

# Run ExifTool for to review image quality

ExifTool is a command line tool that extracts metadata from a variety of different file types. You can read the full tool documentation online [here](). Below is a command designed to extract the information we want for quality control into a csv file:

```
exiftool -r -FileSize -MIMEType -ImageSize -XResolution -YResolution -csv /path/to/directory/for/edited/files > /path/to/your/project/folder/for/the/collection/name-of-file.csv

```
When running this command, you will need to specify the path to the folder you want to scan, for example all edited files. You also need to specify the path and name for the output csv. This is what the different elements of this command mean:

| Element | Purpose |
| --- | --- |
| exiftool | This is the name of the CLI and tells the computer what tool you are using. It won't understand anything else if this portion is missing |
| -r | Recursive. ExifTool will scan all folders and files within the path specified, not just the highest level |
| -FileSize | This extracts information from a metadata field with this name. The size of the file in bytes. |
| -MIMEType | This extracts information from a metadata field with this name. The Multipurpose Internet Mail Extension, a standardized way of expressing types of files and more specific formats. |
| -ImageSize | This extracts information from a metadata field with this name. The pixel dimensions of the image (width x height). |
| -XResolution | This extracts information from a metadata field with this name. The pixel density of the image, usually PPI (pixels per inch). |
| -YResolution | This extracts information from a metadata field with this name. The pixel density of the image, usually PPI (pixels per inch). |




