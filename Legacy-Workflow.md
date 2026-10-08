Most of the materials created at the Digitization Centre will be added to our content management system DSpace for public access. To ensure we are meeting our commitment to preservation, all items should be processed through Archivematica.  

This workflow is for projects which have already been uploaded to DSpace and must be retroactively processed through Archivematica so that they can be assigned AIP UUIDs and File UUIDs that should be stored. These are called Legacy Projects and need to have their metadata in DSpace updated after Archivematica processing. If you are working on a project that has not yet been uploaded into DSpace, please see the New Projects workflow. 

# Detailed workflow diagram
The diagram below shows three phases of a project: digitization, digital preservation, and Digital Collections and Archivematica integration. Although the Digital Preservation Assistant is only responsible for completing the work in the digital preservation phase, they are also tasked with ensuring prior digitization work meets quality assurance standards and subsequent automated integrations between Open Collections and Archivematica are completed correctly. [Click here to view an enlarged version](https://github.com/user-attachments/assets/106fcf25-a412-4b7a-b7de-1b9807a28160)
<img width="100%" alt="Detailed_Legacy_Workflow_Diagram" src="https://github.com/user-attachments/assets/106fcf25-a412-4b7a-b7de-1b9807a28160" />

# Workflow steps and overview

Below is a high level overview of the workflow's steps with links to more detailed pages, which you can also find in the navigation bar to the right.

## Getting started

The first step in any project is becoming familiar with the collection you are working with. This means reviewing all the objects and metadata we have stored locally, the content in DSpace, and the content in Open Collections. 

## Quality control on files

Once you have a sense of the collection, the DPA needs to go through and check each item to ensure we have all the files we need for preservation and that all the files online match correctly. 

## Quality control and preparation of metadata

After closely examining the files, the DPA also checks metadata to ensure it meets the Digitization Centre's metadata standards and matches the digital objects. The DPA also uses OpenRefine to transform the metadata spreadsheet creating during digitization to follow the schema required by Archivematica.

## Re-arranging and re-naming

As needed, the DPA may need to move files to meet the [required directory structures](https://github.com/Digitization-Centre/DPA-Workflows/wiki/Directory-structures-and-naming) or to rename files following our name conventions. 

## Splitting into packages

Depending on its size, a collection may need to be split into multiple Submission Information Packages (SIPs) before ingest into Archivematica.

## Ingest

Once the previous steps are completed, the DPA ingests each package into Archivematica to create AIPs. DSpace then makes regularly scheduled calls to the Archivematica AIPs to retrieve the AIP UUIDs and update existing item metadata accordingly.

