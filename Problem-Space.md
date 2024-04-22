This wiki page contains the following contents:
1. [Project Context](#project-context): Why the GMM project exists and automating a section of FACS within the CEL-Seq2 workflow
2. [Sample Data](#sample-data): A collection of FCS files, Index Primer spreadsheets, and other resources acquired by past intakes
3. [Web Application](#web-application): Overall goals of the FCS and Index primer merge application and current implementations
4. [The Future Of This Repository](#the-future-of-this-repository): Why this repository will not be deployed and it's new purpose as a testbed

## Project Context

### Genomics and Sequencing

```Genomics``` is the study of genomes, focusing on the structure, function, evolution, and mapping of all genetic material within an organism. ```Sequencing``` involves determining the precise order of nucleotides in a DNA or RNA sequence. It is the exact sequence of these nucleotides that determines gene expression and therefore, the set of traits that define an organism. 

Sequencing has a variety of applications, researchers for example can use sequencing data to identify a set of ordered nucleotides that may cause cancer or disease. Thereafter, development for treatments and cures may then follow.

There exists a specific method of sequencing called CEL-Seq2. ```CEL-Seq2``` is a single-cell RNA sequencing protocol used by WEHI researchers and serves as the **FOCUS** for the GMM project.

### CEL-Seq2 Workflow

CEL-Seq2 consists of the following steps:

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/cel_seq2_steps.png">
    <img alt="Diagram of CEL-Seq2 steps" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/cel_seq2_steps.png">
</a>

For a more detailed explanation of the individual steps of the workflow, please consult the [2023 SM1 intake's presentation](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/FInal%20Presentation%20-%20Semester%201%202023%20-%20Genomics%20Metadata%20Multiplexing%20-%20Ian%20Lee,%20Junwei%20Liang,%20Jiayuan%20Liu-20230629_140435-Meeting%20Recording.mp4?csf=1&web=1&e=IrA3jC&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) and their [CEL-Seq2 workflow diagram](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf).

The GMM project exists to identify which parts of the CEL-Seq2 workflow can be automated via software applications. There is a particular focus to **AUTOMATE** manual processes that are both error prone and take a considerable amount of time to do. The 2022 SM1 intake for example, worked on creating a voice assistant that would help researchers create primer index files.

The current goal involves automating a step within the FACS stage. See below.

### Cell Isolation (FACS)

WEHI uses Fluorescent Activated Cell Sorting (FACS), an application of [flow cytometry](https://www.youtube.com/watch?v=ZSF6QFofUts&ab_channel=Henrik%27sLab), via a machine that both sorts the cells and records flow cytometry metadata in the form of FCS (Flow Cytometry Standard) files. The FCS files are then analysed and processed through an application called [FlowJo](https://www.flowjo.com/).

These FCS files are then **MANUALLY** combined with a Index Primer file/spreadsheet (prepared several days before the FACS process by researchers) to produce an experiment spreadsheet. The experiment spreadsheet and the sorted samples are then used in the next step of the CEL-Seq2 workflow.

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/facs_workflow.png">
    <img width="680" alt="Diagram of FACS workflow" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/facs_workflow.png">
</a>

The aforementioned merge process was a point for automation raised by the 2023 SM1 intake. Errors in this process can result in dubious downstream analysis results and sacrifice of efficiency.

## Sample Data
A collection of FCS files, index primer files and other resources can be found in the [```sample_data```](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/sample_data) directory within the repository.

## Web Application

The GMM project aims to implement a web application that **AUTOMATES** the aforementioned merge process between FCS files and the Index Primer file/spreadsheet. This web application is to then be deployed onto WEHI's Milton HPC OnDemand platform for researchers to use anytime.

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/fcs_index_primer_merge.png">
    <img width="300" alt="Diagram of the FCS merge process" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/fcs_index_primer_merge.png">
</a>

### Software Requirements
- **File Processing**: Automatic processing of uploaded FCS files for quick merging
- **Merging Interface**: Intuitive tools for selecting files, specifying merging parameters, and initiating the process
- **Export and Sharing**: Options to export merged data in various formats and share with collaborators
- **Metadata Management**: Enable researchers to edit metadata attributes to align with analysis needs
- **WEHI Accessibility**: Application should be available on WEHI servers for researcher use

### Benefits
- **Time Savings**: Researchers save significant time on data preparation and merging tasks
- **Collaboration**: Enhanced collaboration through easy data sharing and exchange
- **Accuracy**: Automated processes and validation ensure precise results
- **User-Friendly**: The application caters to researchers with varying technical skills

### Developer Notes
- Web application should be modular toeasily accommodate future CEL-Seq2 automations
- Need to consider adding a page for video examples of how to use UI
- WEHI servers are only capable of running full stack R Shiny code (i.e. backend cannot make calls to Python libraries)

### Deployment
The web application will need to be deployed exclusively onto WEHI's servers for 2 reasons:
1. Although this codebase is public, the data and files uploaded to the application is confidential to WEHI
2. Deployment onto external platforms such as AWS costs money

### 1st Implementation (fcslog)
- Developed by the 2023 SM2 intake under the [fcslog](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/fcslog) directory
- For more information (description, features, and limitations) see the [FCSLOG](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/FCSLOG) wiki page

### 2nd Implementation (shiny_app)
- Developed by the 2023-2024 Summer intake under the [shiny_app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app) directory
- For more information (description, features, and limitations) see the [Shiny App](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/shiny_app) wiki page

### Sister Repository (celseq-sample-sheet-generator)
- Developed by Marek Cmero, a Senior Research Officer at WEHI under a **SEPARATE** repository called [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator)
- For more information see [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository) wiki page
- To understand why the sister repository is the **SECONDARY** codebase please read [The Future Of This Repository](#the-future-of-this-repository) section

### 3rd Implementation (gmm)
- Kickstarted by the 2024 Semester 2 intake under the [gmm](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/gmm) directory
- For more information (description, features, and limitations) see the [gmm](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/gmm) wiki page

## The Future Of This Repository

Another repository, [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator) written in  Python/Flask, was concurrently developed by Marek Cmero, a Senior Research Officer at WEHI. The codebase supports 3 operations being:
1. Plate to layout spreadsheet: generates an index primer file based off a template spreadsheet
2. Collate FCS Files: Combines all FCS files into one for operation 3
3. Merge data into spreadsheet: Merges the collated FCS files with the index primer file

Unlike Marek Cmero's celseq-sample-sheet-generator repository, [fcslog](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/fcslog) supports operation 3, while [shiny_app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/shiny_app) supports operation 2. 

It was decided that Marek Cmero's application will be converted into an R Shiny codebase via a [3rd Implementation](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/gmm). This implementation will be **DEPLOYED** onto WEHI servers due to the additional operation(s) the applications provides over the intern's backend implementations.

For more information on how the 3rd implementation will be tested, please visit the [Testing Infrastructure](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Testing-Infrastructure) wiki page.
