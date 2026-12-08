To download a CSV with item-level metadata from DSpace, first login to the site. Navigate to the page for your collection. The url should begin with https://ubc-dams.atmire.us/entities/exhibit/ and the grey bar at the top should show something like "Home - UBC Library Digital Collections - Exhibits - [name of collection]"

Under the search box about half-way down the screen, there will be an "Export" button. Select "Export all results as CSV". This will take you to a processes page while you wait for the CSV to download, which usually takes a minute or so.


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

