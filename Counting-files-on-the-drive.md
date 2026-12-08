Please note, this step will only work if the collection is organized into edited and unedited folders with subfolders within them. See [this page](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Directory-structures-and-naming) for a detailed overview of directory structures and naming conventions.

An example of a properly organized collection (note: only the arrangement within the "objects" folder is relevant for this step):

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
# Post-process spreadsheet tips

After you run this process, you will have a csv output that looks something like this:

| Edited_Folder | Edited_File_Count | Unedited_Folder | Unedited_File_Count |
| --- | --- | --- | --- |
| ID_001 | 3 | ID_001 | 3 |
| ID_002 | 4 | ID_002 | 5 |
| ID_003 | 56 | ID_003 | 56 |
| ID_004 | 2 | ID_005 | 4 |
| ID_005 | 4 | | |

This output is fairly easy to analyze as-is, but some collections will have hundreds of items and/or items with hundreds of pages. To make it easier to determine if the file counts match between the edited and unedited directories I recommend utilizing the follow tips.

In LibreOffice, you can use a formula to check if values in two different cells are equivalent. I like to begin by checking if the digital identifiers match within a row. You can see in the example above, that there is no folder within unedited named "ID_004", which means that "ID_005" is a row above where it is in the edited folder column. We want to first make sure that each row refers to the same object across all columns.

In LibreOffice use the formula:

```
=IF(CELL1=CELL2, "TRUE", "FALSE")
```
You can switch up the true/false values to anything you want, just include the quotations. For example:
```
=IF(B1=D1, "Match", "ERROR MISMATCH")
```
After checking this and fixing any mismatch errors you will then have a table something like this:

| Edited_Folder | Edited_File_Count | Unedited_Folder | Unedited_File_Count | Identifier_Match |
| --- | --- | --- | --- | --- |
| ID_001 | 3 | ID_001 | 3 | Match |
| ID_002 | 4 | ID_002 | 5 | Match |
| ID_003 | 56 | ID_003 | 56 | Match |
| ID_004 | 2 |  |  | ERROR MISMATCH |
| ID_005 | 4 |ID_005 | 4 | Match |

I typically then consolidate the table to this:

| Digital_Identifier | Edited_File_Count | Unedited_File_Count |
| --- | --- | --- | 
| ID_001 | 3 | 3 | 
| ID_002 | 4 |  5 | 
| ID_003 | 56 |  56 |
| ID_004 | 2 |  | 
| ID_005 | 4 | 4 | 

Finally, I then use the same LibreOffice formula to check that the file counts match in the edited and unedited folder. If they don't match, this flags an issue that you should check. Sometimes, it's fine (for example, splitting one page into two, not uploading a blank page, etc.) but it is worth checking.
