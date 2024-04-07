This wiki page contains the following contents:
1. [Description](#description)
2. [Features](#features)
3. [Architecture Overview](#architecture-overview)
4. [Frontend](#frontend)
5. [Backend](#backend)
6. [Installation and Use](#installation-and-use)
7. [The Future Of This Implementation](#the-future-of-this-implementation)

## Description
```FCSLOG``` is the official name of the 2023 SM2 intake's implementation of the web application outlined in the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#web-application) wiki page. The codebase, written in [Flask API (Python)](https://flask.palletsprojects.com/en/3.0.x/), can be found within the [fcslog](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/fcslog) directory.

This web application is capable of merging **raw .fcs files** with their corresponding **Index Primer spreadsheets** to produce an **Flow Cytometry Experiment (excel) spreadsheet**. This process aims to emulate the parsing capabilities of FlowJo while introducing additional functionalities to improve data integration and analysis.

The Experiment spreadsheet is used during the Sequencing and demultiplexing steps. See the [CEL-Seq2 workflow diagram](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf) for more information.

Useful resources related to this codebase:
- [2023 SM2 Presentation](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2FFinal%20Presentation%20%2D%20Semester%202%202023%20%2D%20Genomics%20Metadata%20Multiplexing%2D20231017%5F150540%2DMeeting%20Recording%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)
- [2023 SM2 Technical Notes](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes?csf=1&web=1&e=5UJ6UB)\
- [2023 SM2 Logbook](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/2023%20Semester%202/2023%20S2%20Project%20Logbook.docx?d=wf19f1c1abfd447d880534266aaad8c0f&csf=1&web=1&e=TZGc6n)

## Features
- Outputs a Flow Cytometry Experiment Spreadsheet within a **minute**
- Automatically records the FCS and Index Primer files used to make the Experiment spreadsheet
- Preview functionality for exporting files

## Architecture Overview
<a title="Click to see full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_architecture_overview.png">
    <img width="650" alt="Overview of the application's architecture" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_architecture_overview.png">
</a>

## Frontend
The frontend utilises [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) & [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS).

### User Interface & Wireframes
The frontend was designed via wireframes. The website has a total of 5 pages being the Home, Tutorial, Generator and Contact pages. The following are links to the frontend resources:
- [Wireframes](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/[Wireframe.pdf](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/Wireframe.pdf?csf=1&web=1&e=sjkOLU)?csf=1&web=1&e=sjkOLU)
- [UI Workflow](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_ui_workflow.png)

### Input File Rules
- Requires at least 1 FCS file along with 1 corresponding Index Primer file
- FCS files:
    - Naming Convention: FCS_LC(Plate Number).fcs
    - Example: FCS_LC370.fcs
- Index Primer files:
    - Naming Convention: LC(Plate Number)_Primer.xlsx
    - Example: LC370_Primer.xlsx
- NOTE: The corresponding file of FCS_LC370.fcs is LC370_Primer.xlsx as they share the same plate number
- The [merging mechanism](#merge-mechanism) relies on string comparison to know which files to pair and merge together

### Automatic FCS and Index Primer Organisation
After the merge process, the web application will sort the constituent files into an Index Primer or FCS directory, as seen below:

<a title="Click to see full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_automatic_file_sorting.png">
    <img width="450" alt="Diagram of automatic file organisation" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_automatic_file_sorting.png">
</a>

## Backend

The backend uses [Flask API (Python)](https://flask.palletsprojects.com/en/3.0.x/), [Jupyter](https://docs.jupyter.org/en/latest/) for testing, and some additional dependencies that vary according to the [merge mechanism](#merge-mechanism) design. Additionally the backend architecture is as follows:

<a title="Click to see full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_backend_overview.png">
    <img width="450" alt="Diagram of backend architecture" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_backend_overview.png">
</a>

### Merge Mechanism
The merge mechanism is what is responsible for collating the FCS and Index Primer files together to produce the experiment spreadsheet.

The merge process has 2 steps:
1. Merge by Column: merges the corresponding FCS & Index Primer files together
2. Merge by Row: merges the resultant files from step 1 to produce the Experiment spreadsheet

<a title="Click to see full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_merge_mechanism.png">
    <img width="450" alt="Diagram of the merge mechanism" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/fcslog_images/fcslog_merge_mechanism.png">
</a>

The merge mechanism had 2 backend designs. The 2nd design is currently used.

### Design 1

> Software Dependencies: standard Python libraries (e.g. [os](https://docs.python.org/3/library/os.html) and [glob](https://docs.python.org/3/library/glob.html)), [pandas](https://pandas.pydata.org/docs/), [FlowCytometryTools](https://eyurtsev.github.io/FlowCytometryTools/), [fcsparser](https://pypi.org/project/fcsparser/), [openpyxl](https://openpyxl.readthedocs.io/en/stable/), and [flowkit](https://flowkit.readthedocs.io/en/latest/)

Initially, the approach involved using [fcsparser](https://pypi.org/project/fcsparser/) to extract data from raw FCS files for merging into an Excel sheet. However, this method's limitations became apparent when comparing its output with FlowJo's analytical results.

Drawback: This design fell short as FlowJo not only parses but also analyses data, affecting the integrity of information derived from raw FCS files. Consequently, it was determined that input files should be pre-processed through FlowJo and exported as CSV files for merging.

### Design 2

> Software Dependencies: same as [design 1](#design-1) with the addition of [numpy](https://numpy.org/doc/stable/)

Adopting a refined approach, users now input Excel (.xlsx) files already analyzed by [FlowJo](https://www.flowjo.com/) into our generator. This method ensures the merged CSV file retains the analytical accuracy and detail necessary for subsequent research phases.

### Differences between FlowJo & fcsparser
- Data Transformations: fluorescent values may be manipulated differently
- Compensation Function: used to correct for spectral overlap between fluorochromes in flow cytometry data; functions might be different between both software
- FlowJo Plugins: plugins such as FlowClean can omit or manipulate data

## Installation and Use

### Setting Up Flask
1. Clone the [Genomics-Metadata-Multiplexing](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing) repository where appropriate.
2. Open terminal and change directory (i.e. cd) to Genomics-Metadata-Multiplexing
3. **Create** the virtual environment: ```python3 -m venv .venv```
4. **Activate** the virtual environment: ```. .venv/bin/activate ```
5. Install Flask: ```pip3 install Flask```

### Installing Backend Dependencies
1. Install packages used for data processing:
    - os: ```pip3 install os```
    - shutil: ```pip3 install shutil```
    - pandas: ```pip3 install pandas``` (for creating the dataframe for extracted data) 
    - openpyxl: ```pip3 install openxyl ``` (for read/parse excel file)
2. Install packages for FCS parsing:
    - [fcsparser](https://pypi.org/project/fcsparser/ ): ```pip3 install fcsparser```
    - [flowio](https://github.com/whitews/flowio): ```pip3 install flowio```

### Using The App
1. Move to the ```fcslog``` directory
2. Run the app: ```python3 main.py```

## The Future Of This Implementation
As per the [The Future Of This Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#the-future-of-this-repository) section within the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space) wiki page, this implementation will **NOT** be further developed or deployed.

Instead the fcslog codebase will be used to test the integrity of [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator)'s 3rd operation, being the merge data into spreadsheet (i.e. FCS + Index Primer(s) = Experiment).

See the [Testing Infrastructure](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Testing-Infrastructure) wiki page for more information.