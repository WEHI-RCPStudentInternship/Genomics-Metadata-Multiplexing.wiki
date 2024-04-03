This wiki page contains the following contents:
1. [Description](#description)
2. [Analysis Of Flow Cytometry Tools](#analysis-of-flow-cytometry-tools)
3. [Web Application](#web-application)
4. [Limitations](#limitations)
5. [The Future Of This Implementation](#the-future-of-this-implementation)

## Description
```Shiny-app``` is the official name of the 2023-2024 Summer intake's **PARTIAL** implementation of the web application outlined in the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#web-application) wiki page. The codebase is found under the [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app) directory and has 2 implementations:
- The first was written in [Flask API (Python)](https://flask.palletsprojects.com/en/3.0.x/), and found within the [Shiny for Python](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app/Shiny%20for%20Python) sub-directory 
- The second was written in [R Shiny](https://www.rdocumentation.org/packages/shiny/versions/1.8.1.1), and found within the [Shiny for R](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app/Shiny%20for%20R) sub-directory. 

The 2 implementations convert FCS files into CSV files. FlowKit was used instead of FlowJo for automatic file conversion and merging.

It is important to note that **BOTH** implementations output the same values given the same data. Furthermore, this implementation is considered **PARTIAL** as although it merges multiple FCS files together, it does **NOT** merge the Index Primer files that is needed to produce the Experiement spreadsheet.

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

### Scaling Factor For Channel Values
- Scatter channel is scaled up by a unit of 1024
- Fluoro channel is scaled up by a unit of 1022
> CONCLUSION: FlowKit essentially outputs the **SAME** values as FlowJo (i.e. very close to 100%)

### Values Used By Subject Matter Experts
- Marek Cmero uses FCSParser, which uses scale values
- Question was escalated to a member of the genomics team Peter Hickey, who did **NOT** know
- CSV files provided by Casey and Tracey does not conform to either value which could be due to:
    - CSV files were generated from an older version of FlowJo
    - FlowJo used scale values with additional transform(s)
> CONCLUSION: default to using **SCALE** values but provide the option to use both

## Web Application


## Limitations


## The Future Of This Implementation
