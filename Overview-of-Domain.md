This wiki page contains the following contents:
1. [Project Context](#project-context): Why the GMM project exists & automating a section of FACS within the CEL-Seq2 workflow 
2. [Web Application](#web-application): Overall goals of the FCS & Index primer merge application
3. [1st Implementation](#1st-implmentation): Contributions from the 2023 SM2 intake
4. [2nd Implementation](#2nd-implementation): Contributions from the 2023-2024 Summer Intake
5. [The Future Of This Repository](#the-future-of-this-repository): Why this repository will not be deployed & it's new purpose as a testbed

## Project Context

### Genomics & Sequencing

```Genomics``` is the study of genomes, focusing on the structure, function, evolution, and mapping of all genetic material within an organism. ```Sequencing``` involves determining the precise order of nucleotides in a DNA or RNA sequence. It is the exact sequence of these nucleotides that determines gene expression and therefore, the set of traits that define an organism. 

Sequencing has a variety of applications, researchers for example can use sequencing data to identify a set of ordered nucleotides that may cause cancer or disease. Thereafter, development for treatments and cures may then follow.

There exists a specific method of sequencing called CEL-Seq2. ```CEL-Seq2``` is a single-cell RNA sequencing protocol used by WEHI researchers & serves as the **FOCUS** for the GMM project.

### CEL-Seq2 Workflow

CEL-Seq2 consists of the following steps:


For a more detailed explanation of the individual steps of the workflow, please consult the [2023 SM1 intake's presentation]() and their [CEL-Seq2 workflow diagram]().

The GMM project exists to identify which parts of the CEL-Seq2 workflow can be automated via software applications. There is a particular focus to **AUTOMATE** manual processes that are both error prone & take a considerable amount of time to do. The 2022 SM1 intake for example, worked on creating a voice assistant that would help researchers create primer index files.

The current goal involves automating a step within the FACS stage. See below.

### Cell Isolation (FACS)

WEHI uses Fluorescent Activated Cell Sorting (FACS), an application of [flow cytometry](https://www.youtube.com/watch?v=ZSF6QFofUts&ab_channel=Henrik%27sLab), via a machine that both sorts the cells & records flow cytometry metadata in the form of FCS (Flow Cytometry Standard) files. The FCS files are then analysed & processed through an application called [FlowJo](https://www.flowjo.com/).

These FCS files are then **MANUALLY** combined with a Index Primer file/spreadsheet (prepared several days before the FACS process by researchers) to produce an experiment spreadsheet. The experiment spreadsheet & the sorted samples are then used in the next step of the CEL-Seq2 workflow.

The aforementioned merge process was a point for automation raised by the 2023 SM1 intake. Errors in this process can result in dubious downstream analysis results and sacrifice of efficiency.

## Web Application

The GMM project aims to implement a web application that **AUTOMATES** the aforementioned merge process between FCS files & the Index Primer file/spreadsheet. This web application is to then be deployed onto WEHI servers via R Shiny or Ondemand for researchers to use anytime.

### Objectives
- **Efficient Processing**: Automate the conversion of raw FCS files into analysis-ready formats through advanced algorithms
- **Seamless Merging**: Provide an intuitive interface to merge FCS files with varying metadata, ensuring easy data integration
- **User-Friendly Platform**: Create an accessible Web Application for uploading, processing, and merging files
- **Metadata Management**: Enable researchers to edit metadata attributes to align with analysis needs

### Deliverables
- **File Processing**: Automatic processing of uploaded FCS files for quick merging
- **Merging Interface**: Intuitive tools for selecting files, specifying merging parameters, and initiating the process
- **Export and Sharing**: Options to export merged data in various formats and share with collaborators

### Benefits
- **Time Savings**: Researchers save significant time on data preparation and merging tasks
- **Collaboration**: Enhanced collaboration through easy data sharing and exchange
- **Accuracy**: Automated processes and validation ensure precise results
- **User-Friendly**: The application caters to researchers with varying technical skills

## 1st Implementation

> NOTE: Developed by the 2023 SM2 intake


## 2nd Implementation

> NOTE: Developed by the 2023-2024 Summer intake under the [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app) directory

## The Future Of This Repository

