This wiki page contains the following contents:
1. [Description](#description)
2. [Analysis Of Flow Cytometry Tools](#analysis-of-flow-cytometry-tools)
3. [Web Application](#web-application)
4. [Limitations](#limitations)
5. [The Future Of This Implementation](#the-future-of-this-implementation)

## Description

```shiny_app``` is the official name of the 2023-2024 Summer intake's **PARTIAL** implementation of the web application outlined in the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#web-application) wiki page. The codebase is found under the [shiny_app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app) directory and has 2 implementations:
- The first was written in [Flask API (Python)](https://flask.palletsprojects.com/en/3.0.x/), and found within the [```shiny_for_python```](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app/shiny_for_python) sub-directory 
- The second was written in [R Shiny](https://www.rdocumentation.org/packages/shiny/versions/1.8.1.1), and found within the [```shiny_for_r```](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app/shiny_for_r) sub-directory. 

The 2 implementations convert FCS files into CSV files. FlowKit was used instead of FlowJo for automatic file conversion and merging.

It is important to note that **BOTH** implementations output the same values given the same data. Furthermore, this implementation is considered **PARTIAL** as although it merges multiple FCS files together, it does **NOT** merge the Index Primer files that is needed to produce the Experiment spreadsheet.

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_project_scope.png">
    <img width="610" alt="Diagram of Shiny-app project scope" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_project_scope.png">
</a>

Before the development of the FCS merge app, an analysis into the differences between flow cytometry tools such as [FlowJo](https://www.flowjo.com/), [FCSParser](https://pypi.org/project/fcsparser/), [FlowCytometryTools (FlowIO)](https://eyurtsev.github.io/FlowCytometryTools/) and [FlowKit](https://flowkit.readthedocs.io/en/latest/) was conducted to ascertain which software package was best suited to help in the FCS merge process. Naturally, this analysis will form a part of this wiki page.

Useful resources related to this codebase:
- [2023-2024 Summer Presentation](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Summer%20Technical%20Notes?csf=1&web=1&e=mrHFuX)
- [2023-2024 Summer Presentation Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Summer%20Technical%20Notes/Final%20Presentation.pptx?d=wcb4c4e99ea554a9485e22c62a45c5bac&csf=1&web=1&e=AQTtAe)
- [2023-2024 Summer Technical Notes](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/Final%20Presentation%20Summer%202023%202024%20GMM.mp4?csf=1&web=1&e=LarPbk&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

## Analysis Of Flow Cytometry Tools

### Flow Cytometry Tools
- [FlowJo](https://www.flowjo.com/), [FlowCytometryTools (FlowIO)](https://eyurtsev.github.io/FlowCytometryTools/), and [FlowKit](https://flowkit.readthedocs.io/en/latest/) are software tools used for single-cell flow cytometry data analysis
- [FCSParser (PyPI)](https://pypi.org/project/fcsparser/) is a Python package that reads FCS files.

### Things To Note
- FCSParser and FlowIO output to the same data format
- FlowJo scale values output is the same as FCSParser and FlowIO
- FlowKit transforms can be applied to FlowJo scale values to become channel values

### Scale And Channel Values
- ```Scale``` values are the **RAW** values from the FCS file
- ```Channel``` values are **TRANSFORMED** scale values and fall into two types:
    - ```Scatter``` channel requires a **linear** transformation
    - ```Fluoro``` channel requires a **logicle** transformation
<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_channel_types.png">
    <img width="610" alt="Diagram of Channel value breakdown" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_channel_types.png">
</a>

### Scaling Factor For Channel Values
- Scatter channel is scaled up by a unit of 1024
- Fluoro channel is scaled up by a unit of 1022
> CONCLUSION: FlowKit essentially outputs the **SAME** values as FlowJo (i.e. very close to 100%)
<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_flowjo_flowkit_comparison.png">
    <img width="610" alt="Diagram of scaling factor analysis" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_flowjo_flowkit_comparison.png">
</a>

### Values Used By Subject Matter Experts
- Marek Cmero uses FCSParser, which uses scale values
- Question was escalated to a member of the genomics team Peter Hickey, who did **NOT** know
- CSV files provided by Casey and Tracey does not conform to either value which could be due to:
    - CSV files were generated from an older version of FlowJo
    - FlowJo used scale values with additional transform(s)
> CONCLUSION: default to using **SCALE** values but provide the option to use both

## Web Application
The [```shiny_for_python```](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app/shiny_for_python) and [```shiny_for_r```](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app/shiny_for_r) have the **SAME** user interface. Both implementations have the following features:
- Upload one or multiple FCS files;
- Parse into scale-value results and channel-value results automatically
- FCS merge mechanism
- Display merged dataset on screen (either scale-value or channel-value)
- Download a CSV file in the value-format you choose

The following are links to **VIDEO DEMOS**:
- [Shiny for R](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2023%2D2024%20Summer%20Technical%20Notes%2FShiny%20web%2FShiny%20for%20R%2Fapp%5FR%5Ffinal%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopiedShareExpControl%2Eview)
- [Shiny for Python](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2023%2D2024%20Summer%20Technical%20Notes%2FShiny%20web%2FShiny%20for%20Python%2Fapp%5Fpython%5Ffinal%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopiedShareExpControl%2Eview)

### Software Dependencies
For the Shiny for Python implementation, see the [README.md](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app/Shiny%20for%20R) for installation instructions
<table>
    <tr>
        <th>shiny_for_r</th>
        <th>shiny_for_python</th>
    </tr>
    <tr>
        <th>
            - FCSParser, FlowKit, Shiny, Pandas and pathlib
        </th>
        <th>
            - R Libraries: Reticulate and Shiny <br>
            - Uses a Python script, see func.py <br>
            - Choose a Python interpreter with FCSParser and FlowKit within func.py <br>
            - Numpy
        </th>
    </tr>
</table>

### shiny_for_python Backend Logic
<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_python_backend_logic.png">
    <img width="610" alt="Diagram of the Shiny for Python backend logic" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_python_backend_logic.png">
</a>

### shiny_for_r Backend Logic
<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_r_backend_logic.png">
    <img width="610" alt="Diagram of the Shiny for R backend logic" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/shiny_app_images/shiny_app_r_backend_logic.png">
</a>

## Limitations
The limitations mentioned in this section explains why there were exists a Python and R versions.

This codebase has problems with deployment on WEHI's [Milton HPC on Open OnDemand](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/_layouts/15/Doc.aspx?sourcedoc=%7B488B868B-75AA-460E-AEA8-ACE0EF2CC5E2%7D&file=Technical%20Notes%20Shiny.docx&action=default&mobileredirect=true&isSPOFile=1) platform due to:
- Do not have permission to install Flowkit and FCSparser on default Python interpreter
- Tried to bypass restrictions using virtual environments:
    - Successfully install FCSparser
    - FlowKit requires Python version ≥ 3.7, but virtual environments are stuck at 3.6 and do not know how upgrade

## The Future Of This Implementation
As per the [The Future Of This Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#the-future-of-this-repository) section within the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space) wiki page, this implementation will NOT be further developed or deployed.

Instead the [shiny_app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app) codebase will be used to test the integrity of [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator)'s 2nd operation, being the collate FCS files (i.e. merge multiple FCS files together).

See the [Testing Infrastructure](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Testing-Infrastructure) wiki page for more information.
