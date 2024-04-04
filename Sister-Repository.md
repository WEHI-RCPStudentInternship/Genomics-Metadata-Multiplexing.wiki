This wiki page contains the following contents:
1. [Description](#description)
2. [Features](#features)
3. [Input Files](#input-files)
4. [Project Structure](#project-structure)
5. [Dependencies And Usage](#dependencies-and-usage)
6. [Goal Overview For The GMM Team](#goal-overview-for-the-gmm-team)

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

## Project Structure
- ```app.py```: This is the main Python script that runs the Flask application
- ```fcs_data.csv```: This is a CSV file that stores the processed FCS data
- ```prototypes/```: This directory contains Jupyter notebooks used for prototyping the data processing scripts
- ```static/```: This directory contains static files for the Flask application
- ```templates/```: This directory contains HTML templates for the Flask application
- ```uploads/```: This directory is where the uploaded FCS files are stored

## Dependencies And Usage
1. Ensure you have Python and Flask installed on your machine.
2. Run the ```app.py``` script to start the Flask application.
3. Navigate to the application in your web browser to upload and process FCS files.

## Goal Overview For The GMM Team
Since this repository is now the **PRIMARY** codebase for development and deployment, all interns and open source contributors part of GMM team are tasked with 2 more tasks to finish this project:
1. Testing: The 3 operations mentioned above need to be tested for validity
2. Deployment Overhaul: The web application needs to be redesigned to exclusively run on WEHI resources only 

### Before Contributing To The Sister Repository
1. All code developed by interns & open source contributors must be made on the [gmm]() branch
2. Development must be related to one of the following topics:
    - Testing: comparing the outputs of the celseq-sample-sheet-generator to the Genomics-Metadata-Multiplexing repository
    - Deployment: matters relating to making the web application available to WEHI's internal servers
3. When the testing & deployment phases are done, the gmm branch may be merged to [main]()

### Testing
Due to the lack of test data, this codebase needs to tested extensively before the deployment overhaul phase. For an **OVERVIEW** of how testing will be conducted, read the [The Future Of This Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#the-future-of-this-repository) section within the Problem Space wiki page. Otherwise, refer to the [Testing Infastructure](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Testing-Infrastructure) wiki page.

### Deployment Overhaul
The web application is currently deployed externally on AWS Elastic Beanstalk which is costing WEHI money. The web application needs to be deployment on [WEHI's Milton HPC on Ondemand](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/_layouts/15/Doc.aspx?sourcedoc=%7B488B868B-75AA-460E-AEA8-ACE0EF2CC5E2%7D&file=Technical%20Notes%20Shiny.docx&action=default&mobileredirect=true&isSPOFile=1) to prevent expenses.
