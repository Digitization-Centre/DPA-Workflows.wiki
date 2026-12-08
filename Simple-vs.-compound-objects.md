# Intellectual entities

A specific intellectual creation. In the Functional Requirements for Bibliographic Records (FRBR) this would be considered an Expression. 

We create description at the item level, so in almost every case one row of metadata will correspond to one intellectual entity. 

Note that an intellectual entity can sometimes be broken down into smaller intellectual entities. In the case of a newspaper, each article could be considered an intellectual entity. For our purposes at the Digitization Centre, the level we describe objects at may depend on the collection we are working with.


# Simple objects

A simple object has one file that corresponds to one intellectual entity (and most importantly one row of metadata). 

For example, think of a photograph on your cell phone of your pet. If we were to upload this to Open Collections, the item might be called "Photograph of fluffy" and there would be one file associated with this description. We may upload a dozen photographs of your pet, but we describe at the item level so each photo would have a different description and one file/photo would match one row of metadata in our spreadsheet.

[Here is an example in Open Collections](https://dx.doi.org/10.14288/1.0217017)

# Compound objects

A compound object has multiple files that correspond to one row of metadata (or one metadata record).

For example, when we digitize books we scan every individual page and end up with many files. We'll describe the book and upload it to Open Collections as a whole and there may be hundreds of files (each representing a page) that make up this book.

[Here is an example in Open Collections](https://dx.doi.org/10.14288/1.0421801)

# Examples

| Intellectual entity description | Hypothetical edited files | Simple or compound | Rationale |
| --- | --- | --- | --- |
| A photograph | UL_8765.tif | Simple | There is one file that alone represents the intellectual entity |
| A photograph with annotations on the back | UL_8765_001.tif ; UL_8765_002.tif | Compound | There are two files, presumably one showing the actual photograph (front) and the other showing the annotations (back) | 
| A pot | IBF_746.tif | Simple | There is one file. If there were multiple files (for example, one showing engravings on the base of the pot) then it would be a compound object |
| A book | HBC_001.tif ; HBC_002.tif ; HBC_003.tif etc. | Compound | There are multiple files, presumably each a page |


# Summary and key points

Whether an intellectual entity is simple or compound only impacts the Digital Preservation Assistant workflows in a few ways:
1. Compound objects need to be organized into folders labeled with the digital identifier of the intellectual object. The files need to be labeled with the digital identifier and then "_###" after to give each file a unique name. Simple objects do not need to be put into folders, unless you are working with a mix of simple and compound objects within a collection. In this case, all objects must be put into folders.
2. If you have compound objects, the metadata.csv file will point to the folder that corresponds to the intellectual entity rather than individual files. 