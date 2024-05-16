> NOTE: This page is not up-to-date, the GMM codebase has been migrated to the [```celseq-sample-sheet-generator```](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator) repository and thus share the same code. The documentation below pertains to the Marek's codebase **BEFORE** the aforementioned migration.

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

## Features
The web application has 3 operations:
1. **Plate Layout to Spreadsheet**: Users can generate a sample (primer index) spreadsheet from a colour-coded plate design
2. **Collate FCS Data**: The application can collate (i.e. merge) data from multiple FCS files into a single CSV file
3. **Merge FCS Data**: The application can merge FCS data with a primer index spreadsheet to make an experiment spreadsheet

## Input Files
In order to support the 3 operations mentioned above, an assortment of the following files are needed depending on the operation:
- **Plate spreadsheet**: a representation of the plate for a given experiment. This contains the well locations for the colour-coded sample locations. This is parsed and turned into a row-wise TSV (Tab Separated Values) representation.
- **FCS file**: output file generated FACS machine.
- **Sample sheet (i.e. Index Primer)**: contains cell indexes; this is what we want to merge the data into.
- **Template sheet**: template for the sample sheet. If the user has started from a plate spreadsheet, they will want to use this template to insert the correct samples into the right well-position row. The indexes are always the same per row, so the template stays the same. If the user just wants to add the FACS data to their existing spreadsheet, they will upload a sample sheet instead of a template sheet.

## Project Structure
- `app.py`: This is the main Python script that runs the Flask application
- `fcs_data.csv`: This is a CSV file that stores the processed FCS data
- `prototypes/`: This directory contains Jupyter notebooks used for prototyping the data processing scripts
- `static/`: This directory contains static files for the Flask application
- `templates/`: This directory contains HTML templates for the Flask application
- `uploads/`: This directory is where the uploaded FCS files are stored

## Dependencies And Usage
1. Ensure you have Python and Flask installed on your machine.
2. Run the `app.py` script to start the Flask application.
3. Navigate to the application in your web browser to upload and process FCS files.

## Goal Overview For The GMM Team
The operations/function provided by `operations.py` need to be streamlined into 1 feature via a script. Thereafter, this streamlined script needs to be integrated with the [R Shiny application](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM) for testing and deployment onto WEHI's Milton HPC Ondemand R Shiny services.
