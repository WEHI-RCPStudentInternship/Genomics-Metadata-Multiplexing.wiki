This wiki page contains the following contents:
1. [Project Context](#project-context): Why the GMM project exists & automating a section of FACS within the CEL-Seq2 workflow 
2. [Web Application](#web-application): Overall goals of the FCS & Index primer merge application
3. [2023 SM1 Implementation](#2023-sm1-implmentation): Contributions from the 3rd GMM intake
4. [2023-2024 Summer Implementation](#2023-2024-summer-implmentation): Contributions from the 4th GMM Intake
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



## Web Application
### Objectives
- **Efficient Processing**: Automate the conversion of raw FCS files into analysis-ready formats through advanced algorithms
- **Seamless Merging**: Provide an intuitive interface to merge FCS files with varying metadata, ensuring easy data integration
- **User-Friendly Platform**: Create an accessible Web Application for uploading, processing, and merging files
- **Metadata Management**: Enable researchers to edit metadata attributes to align with analysis needs

### Deliverables
- **File Processing**: Automatic processing of uploaded FCS files for quick merging
- **Merging Interface**: Intuitive tools for selecting files, specifying merging parameters, and initiating the process
- **Export and Sharing**: Options to export merged data in various formats and share with collaborators

### Intended Outcomes
- **Time Savings**: Researchers save significant time on data preparation and merging tasks
- **Collaboration**: Enhanced collaboration through easy data sharing and exchange
- **Accuracy**: Automated processes and validation ensure precise results
- **User-Friendly**: The application caters to researchers with varying technical skills

## 2023 SM1 Implementation


## 2023-2024 Summer Implementation


## The Future Of This Repository





# **GMM Workflow**

It is important to have a look at the full overview of the Genomics Metadata Multiplexing process.

[GMM Workflow Diagram Ver 3.0.pdf](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf)

See more details in [the presentation of the second intake - Semester 1 2023](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Onboarding-Checklist#:~:text=Presentation%20of%20the%20second%20intake%20%2D%20Semester%201%202023)

# **FCS focus early in the process**

The FCS file merging process is performed by researchers day-to-day as an essential part of flow cytometry. We aim to replace the current manual operation with a simple automated process that can boost efficiency and accuracy.

# **Stages**
The FCS file process happens during the cell isolation step of the entire genomics multiplexing process.
<img width="613" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/125416012/bf816c9e-aa71-4d41-a1ee-e4ec2ca6a929">

This cell isolation is a delicate yet crucial process, which involves manual manipulation of data from FCS files to spreadsheets. Errors in this process can result in dubious downstream analysis results and sacrifice of efficiency. 
Hence, this project aims to automate this step with machine functions at the backend, which avoids prone-to-error human operations. 
