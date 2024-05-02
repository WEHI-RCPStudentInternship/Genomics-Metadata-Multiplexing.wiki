This wiki page contains the following contents:
1. [Project Context](#project-context): Why the GMM project exists and automating a section of FACS within the CEL-Seq2 workflow
2. [Sample Data](#sample-data): A collection of FCS files, Index Primer spreadsheets, and other resources acquired by past intakes
3. [Web Application](#web-application): Overall goals of the FCS and Index primer merge application and current implementations
4. [List Of Web Implementation](#list-of-web-implementations): A list of the current and past implementations that aim to satisfy the specifications mentioned in the [Web Application](#web-application) section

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
A collection of FCS files, index primer files and other resources can be found in the [`sample_data`](https://wehieduau.sharepoint.com/:u:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Code.zip?csf=1&web=1&e=UUufQb) folder within WEHI Sharepoint.

## Web Application

The GMM project aims to implement a web application that **AUTOMATES** the aforementioned merge process between FCS files and the Index Primer file/spreadsheet. This web application is to then be deployed onto WEHI's Milton HPC OnDemand platform for researchers to use anytime.

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/fcs_index_primer_merge.png">
    <img width="300" alt="Diagram of the FCS merge process" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/fcs_index_primer_merge.png">
</a>

### Software Requirements
- **File Processing**: Automatic processing of uploaded FCS files for quick merging
- **Merging Interface**: Intuitive tools for selecting files, specifying merging parameters, and initiating the process
- **WEHI Accessibility**: Application should be available on WEHI servers for researcher use

### Benefits
- **Time Savings**: Researchers save significant time on data preparation and merging tasks
- **Accuracy**: Automated processes and validation ensure precise results
- **User-Friendly**: The application caters to researchers with varying technical skills

### Developer Notes
- Web application should be modular to easily accommodate future CEL-Seq2 automations
- Need to consider adding a page for video examples of how to use UI
- WEHI's Milton HPC Ondemand's R Shiny services can only use a limited of Python being version 3.6

### Deployment
The web application will need to be deployed exclusively onto WEHI's servers for 2 reasons:
1. Although this codebase is public, the data and files uploaded to the application is confidential to WEHI
2. Deployment onto external platforms such as AWS Beanstalk costs money

## List Of Web Implementations

### FCSLOG (1st Implementation)
- Developed by the 2023 SM2 intake under the [fcslog](https://wehieduau.sharepoint.com/:u:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Code.zip?csf=1&web=1&e=Ay78xU) folder on WEHI Sharepoint
- For more information (description, features, and limitations) see the [FCSLOG](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/FCSLOG) wiki page
- Status: **Archived/Unused**

### shiny_app (2nd Implementation)
- Developed by the 2023-2024 Summer intake under the [shiny_app](https://wehieduau.sharepoint.com/:u:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Code.zip?csf=1&web=1&e=Ay78xU) folder on WEHI Sharepoint
- For more information (description, features, and limitations) see the [Shiny App](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/shiny_app) wiki page
- Status: **Archived/Unused**

### celseq-sample-sheet-generator (Sister Repository)
- Developed by Marek Cmero, a Senior Research Officer at WEHI under a **SEPARATE** repository called [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator)
- For more information see [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository) wiki page
- Status: **Archived/Unused**

### GMM (3rd Implementation)
- The **CURRENT** implementation kickstarted by the 2024 Semester 1 intake which is the [current repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing?tab=readme-ov-file#acknowledgements)
- For more information (description, features, and limitations) see the [GMM](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/gmm) wiki page
- Status: Tested and Deployed