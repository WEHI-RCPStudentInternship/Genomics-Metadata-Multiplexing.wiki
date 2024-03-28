To get started with the GMM project, please familiarise yourself with the following resources:
1. [Intake Presentations](#intake-presentations)
2. [WEHI Sharepoint](#wehi-sharepoint)
3. [Codebase Essentials](#codebase-essentials)
4. [GMM Concepts](#gmm-concepts)

## Intake Presentations
| Intake | Presentations | Key Takeaways |
|:--------|:--------|:---------------|
| 2022 S2 | [Video]() <br> [Slides]() | - Established the project foundation, highlighting the significance of genomics and sequencing. <br> - Introduced the concept of multiplexing and its efficiency for sequencing multiple samples. <br> - Discussed the importance of understanding DNA, RNA, and mRNA in the context of genomics research. |
| 2023 S1 | [Video]() <br> [Slides]() | - Narrowed the project scope to focus on developing an FCS file converter. <br> - Highlighted the need to combine experiment results and primer index files into a single file for easy analysis. <br> - Emphasized the importance of streamlining the data processing workflow for researchers. |
| 2023 S2 | [Video]() <br> [Slides]() | - Advanced web application development using Shiny/Python. <br> - Aimed to automate the merging of FCS files and primer index files based on channel values. <br> - Addressed the technical challenge of ensuring data integrity through precise file indexing. |
| 2023-2024 Summer | [Video](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/Final%20Presentation%20Summer%202023%202024%20GMM.mp4?csf=1&web=1&e=QWChPd) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20-%202024%20Summer%20Technical%20Notes/Final%20Presentation.pptx?d=wcb4c4e99ea554a9485e22c62a45c5bac&csf=1&web=1&e=ZxcRQ4) <br> [Summary](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20-%202024%20Summer%20Technical%20Notes/Student%20Internship%20Program%20One%20Page%20Summary%20(Genomics%20Metadata%20Multiplexing).docx?d=w08cff4fd371543c6aa77bd7031746cbc&csf=1&web=1&e=t9j4WT) | - Showcased the user-friendly web application that simplifies raw FCS file handling. <br> - Demonstrated the application's capability to save researchers time by automating file processing and merging. <br> - Discussed plans for enhancing the application's features and improving accessibility for all researchers. |
| 2024 S1 | [Video]() <br> [Slides]() | - Reorganise documentation & provide missing explanations to directories with no README.md <br> - Set up testing infrastructure for code to be deployed <br> - Explore methods for deploying FCS web application onto WEHI servers |

## WEHI Sharepoint
   > Login to WEHI Sharepoint required
   - [Technical Notes](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing?csf=1&web=1&e=5aZswc) (all intakes): A comprehensive collection of documents detailing the project's technical background, development challenges, and solutions. This resource is invaluable for new team members looking to get up to speed.
   - [Workflow diagram](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/[Wireframe.pdf](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/Wireframe.pdf?csf=1&web=1&e=qdygSi)?csf=1&web=1&e=qdygSi) (developed by 2023 SM1): This diagram provides a visual overview of the project's data processing workflow, illustrating the interaction between different components and stages. It's a valuable tool for grasping the overall process flow.
   - [Web application wireframe](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/Workflow%20Diagram.pdf?csf=1&web=1&e=EQbQQG) (developed by 2023 SM2): The wireframe for the web application offers insights into the layout and design considerations of the user interface. It's crucial for developers and designers involved in the application's development.
   - Web Application (developed by 2023-2024 Summer): [Shiny for R codebase](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/Shiny-app/Shiny%20for%20R/app_R_final.R), [Shiny for R demo](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2023%2D2024%20Summer%20Technical%20Notes%2FShiny%20web%2FShiny%20for%20R%2Fapp%5FR%5Ffinal%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview), [Shiny for Python codebase](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/Shiny-app/Shiny%20for%20Python/app_python_final.py) & [Shiny for Python demo](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2023%2D2024%20Summer%20Technical%20Notes%2FShiny%20web%2FShiny%20for%20Python%2Fapp%5Fpython%5Ffinal%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)

## Codebase Essentials
   > Disambiguation: This [wiki](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki) refers to the [GMM Intern/Open Source Contributor codebase](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing) (SECONDARY codebase)
   - Marek Cmero's [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator) (PRIMARY codebase)
   - [FCS Test Data](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Data): used to test Marek Cmero's codebase against this codebase
   - [fcsparser (PyPI)](https://pypi.org/project/fcsparser/): a software dependency used by the 2023-2024 Summer intake

## GMM Concepts
- [GMM Dictionary](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Dictionary) (authored by 2024 SM1): A comprehensive list of definitions to help onboarders learn about the project
- [GMM Domain Overview](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Overview-of-Domain): Explains the objectives, & benefits of this project
- [Flow Cytometry Basics](https://www.youtube.com/watch?v=ZSF6QFofUts) - YouTube


