# Welcome to the Genomics-Metadata-Multiplexing (GMM)

## Overview

The GMM project at WEHI aims to transform the handling and analysis of flow cytometry data. By developing a user-friendly web application, this initiative seeks to streamline the processing of raw FCS files, integrating advancements in data merging and analysis to enhance research efficiency.

The GMM project's workflow is centred around streamlining the conversion and merging flow cytometry data (.fcs files) into analysis-ready formats. Key to this process is the [GMM Workflow Diagram Ver 3.0](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf), which provides a comprehensive overview of the project's stages.

For more information, please visit [Genomics Metadata Multiplexing Student Interns Project](https://wehi-researchcomputing.github.io/students-genomics-metadata.html) and [Overview of Domain](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Overview-of-Domain) page.

## Current Objectives

The project's transition to Shiny/R aims to:
- **Leverage R's Rich Ecosystem**: Utilize the extensive packages and tools available in R for statistical analysis and visualisation.
- **Enhance User Experience**: Improve the web application's interface and functionality, making it more intuitive for researchers.
- **Streamline Development**: Simplify the codebase and maintenance by leveraging the native R support in Shiny.


## Onboarding Checklist

To get started with the GMM project, please familiarise yourself with the following resources:

1. **Intake Presentations**:

| Intake | Key Takeaways |
|:--------|:---------------|
| 2022 S2 | - Established the project foundation, highlighting the significance of genomics and sequencing. <br> - Introduced the concept of multiplexing and its efficiency for sequencing multiple samples. <br> - Discussed the importance of understanding DNA, RNA, and mRNA in the context of genomics research. |
| 2023 S1  | - Narrowed the project scope to focus on developing an FCS file converter. <br> - Highlighted the need to combine experiment results and primer index files into a single file for easy analysis. <br> - Emphasized the importance of streamlining the data processing workflow for researchers. |
| 2023 S2 | - Advanced web application development using Shiny/Python. <br> - Aimed to automate the merging of FCS files and primer index files based on channel values. <br> - Addressed the technical challenge of ensuring data integrity through precise file indexing. |
| 2023-2024 Summer | - Showcased the user-friendly web application that simplifies raw FCS file handling. <br> - Demonstrated the application's capability to save researchers time by automating file processing and merging. <br> - Discussed plans for enhancing the application's features and improving accessibility for all researchers. |
| 2024 S1 | - Reorganise documentation & provide missing explanations to directories with no README.md <br> - Set up testing infrastructure for code to be deployed <br> - Explore methods for deploying FCS web application onto WEHI servers |

For more information, please visit the [Onboarding Checklist](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Onboarding-Checklist) page.

2. **Assets**:
   > All files must be accessed through WEHI SharePoint.
   - [Technical Notes](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing?csf=1&web=1&e=5aZswc): A comprehensive collection of documents detailing the project's technical background, development challenges, and solutions. This resource is invaluable for new team members looking to get up to speed.
   - [Workflow diagram](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/[Wireframe.pdf](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/Wireframe.pdf?csf=1&web=1&e=qdygSi)?csf=1&web=1&e=qdygSi): This diagram provides a visual overview of the project's data processing workflow, illustrating the interaction between different components and stages. It's a valuable tool for grasping the overall process flow.
   - [Web application wireframe](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/Workflow%20Diagram.pdf?csf=1&web=1&e=EQbQQG): The wireframe for the web application offers insights into the layout and design considerations of the user interface. It's crucial for developers and designers involved in the application's development.

3. **Key Tools and Resources**:
   - [fcsparser - PyPI](https://pypi.org/project/fcsparser/)
   - [Flow Cytometry Basics - YouTube](https://www.youtube.com/watch?v=ZSF6QFofUts)
   - [GMM GitHub Repo](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing)
   - [Shiny App for R and Python](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/Shiny-app/) and [Recorded Demo](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20-%202024%20Summer%20Technical%20Notes/Shiny%20web?csf=1&web=1&e=rDSJiv)
   - [FCS Test Data](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Data)
   - [celseq-sample-sheet-generator by Marek Cmero](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator) (PRIMARY codebase)
