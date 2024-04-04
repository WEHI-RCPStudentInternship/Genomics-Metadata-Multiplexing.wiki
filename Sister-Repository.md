This wiki page contains the following contents:
1. [Description](#description)
2. [Features](#features)
3. [Input Files](#input-files)
4. [Testing](#testing)
5. [Deployment Overhaul](#deployment-overhaul)
6. [Before Contributing To This Repository](#before-contributing-to-this-repository)

## Description
The sister repository, [```celseq-sample-sheet-generator```](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator), was concurrently developed by Marek Cmero, a Senior Research Officer at WEHI.

Written in Python using [Flask API](https://flask.palletsprojects.com/en/3.0.x/), Marek Cmero's [application features](#features) goes beyond the scope of the [proposed web application](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#web-application) within [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space) wiki page. The application is designed to:
- Take plate designs and convert them to a row-wise (primer index) spreadsheet showing sample ID for each well position.
- Extract well metadata from FCS files and convert this to a well position naming scheme (e.g., A1, A2 etc.)
- Take a row-wise sample (experiment) spreadsheet and integrate FACS data into it, merging by plate, sample ID and well position.

To understand **WHY** the sister repository is the **PRIMARY** codebase for development and deployment, please read the [The Future Of This Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#the-future-of-this-repository) section within the Problem Space wiki page.

## Features
The web application has 3 operations:
1. **Plate Layout to Spreadsheet**: Users can generate a sample (primer index) spreadsheet from a colour-coded plate design
2. **Collate FCS Data**: The application can collate (i.e. merge) data from multiple FCS files into a single CSV file
3. **Merge FCS Data**: The application can merge FCS data with a primer index spreadsheet to make an experiment spreadsheet

## Input Files
In order to support the 3 operations mentioned above, an assortment of the following files are needed depending on the operation:
- **Plate spreadsheet**: a representation of the plate for a given experiment. This contains the well locations for the colour-coded sample locations. This is parsed and turned into a row-wise tsv representation.
- **FCS file**: output file generated FACS machine.
- **Sample sheet (i.e. Index Primer)**: contains cell indexes; this is what we want to merge the data into.
- **Template sheet**: template for the sample sheet. If the user has started from a plate spreadsheet, they will want to use this template to insert the correct samples into the right well-position row. The indexes are always the same per row, so the template stays the same. If the user just wants to add the FACS data to their existing spreadsheet, they will upload a sample sheet instead of a template sheet.

## Testing


## Deployment Overhaul


## Before Contributing To This Repository
1. All code developed by interns & open source contributors must be made on the [gmm]() branch
2. Development must be related to one of the following topics:
    - Testing: comparing the outputs of the celseq-sample-sheet-generator to the Genomics-Metadata-Multiplexing repository
    - Deployment: matters relating to making the web application available to WEHI's internal servers
3. When the testing & deployment phases are done, the gmm branch may be merged to [main]()
