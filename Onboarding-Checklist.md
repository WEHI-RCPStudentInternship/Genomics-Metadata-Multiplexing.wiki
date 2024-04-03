To get started with the GMM project, please familiarise yourself with the following resources:
1. [GMM Concepts](#gmm-concepts)
2. [Intake Presentations](#intake-presentations)
3. [WEHI Sharepoint](#wehi-sharepoint)
4. [Codebase Essentials](#codebase-essentials)
5. [Sister Repository](#sister-repository)
6. [Flow Cytometry Software Packages](#flow-cytometry-software-packages)
7. [Viewing Raw FCS Files](#viewing-raw-fcs-files)

## GMM Concepts
- [Dictionary](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Dictionary) (authored by 2024 SM1): A comprehensive list of definitions to help on-boarders learn about the project while watching past presentations
- [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space): Explains the project context, objectives & future of this repository
- [Flow Cytometry Basics](https://www.youtube.com/watch?v=ZSF6QFofUts): Important as FACS is an application of flow cytometry

## Intake Presentations
A complete overview of the contributions of past intakes.
| Intake | Presentations | Key Takeaways |
|:--------|:--------|:---------------|
| 2022 SM2 | [Video](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2022%20Semester%202%20%20Technical%20Notes%2FRecordings%2FStudent%20Presentation%2FSemester%20Summer%202022%2D2023%20Nan%2C%20Yujean%2C%20Luke%2C%20Christopher%20Student%20Presentations%2D20230309%5F120355%2DMeeting%20Recording%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2022%20Semester%202%20%20Technical%20Notes/Presentations/general%20presentation.pptx?d=w21df1fb16025419499e0b82385007d12&csf=1&web=1&e=DQPQiJ) | - Provided the first mockup of the CEL-Seq2 workflow with brief explanations <br> - Attempted to automate the recording of Index Primer files via voice assistant|
| 2023 SM1 | [Video](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2FFInal%20Presentation%20%2D%20Semester%201%202023%20%2D%20Genomics%20Metadata%20Multiplexing%20%2D%20Ian%20Lee%2C%20Junwei%20Liang%2C%20Jiayuan%20Liu%2D20230629%5F140435%2DMeeting%20Recording%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/_layouts/15/Doc.aspx?sourcedoc=%7B30ACDBAE-D620-42C3-97D4-50D2201052A4%7D&file=Final%20Presentation%20Genomics%20Metadata%20Multiplexing.pptx&action=edit&mobileredirect=true) | - Improved the initial  CEL-Seq2 workflow mockup to generate a comprehensive workflow diagram that helped identify points for software automation <br> - Created a database schema that highlights the relationship between the samples, wells, plates & FACS data <br> - Identified the need for automating the FCS & primer index manual merge process |
| 2023 SM2 | [Video](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2FFinal%20Presentation%20%2D%20Semester%202%202023%20%2D%20Genomics%20Metadata%20Multiplexing%2D20231017%5F150540%2DMeeting%20Recording%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview) | - Created 1st implementation of web application called [fcslog](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/fcslog) <br> - Found their implementation of a parser to produce a different result to FlowJo <br> - Researched potential causes for differences in output |
| 2023-2024 Summer | [Video](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/Final%20Presentation%20Summer%202023%202024%20GMM.mp4?csf=1&web=1&e=QWChPd) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20-%202024%20Summer%20Technical%20Notes/Final%20Presentation.pptx?d=wcb4c4e99ea554a9485e22c62a45c5bac&csf=1&web=1&e=ZxcRQ4) <br> [Summary](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20-%202024%20Summer%20Technical%20Notes/Student%20Internship%20Program%20One%20Page%20Summary%20(Genomics%20Metadata%20Multiplexing).docx?d=w08cff4fd371543c6aa77bd7031746cbc&csf=1&web=1&e=t9j4WT) | - Created 2nd implmentation of the web application called [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app) <br> - Implementation merges FCS files together, but not with the index primer file<br> - Could not deploy web application to WEHI servers due to software restrictions |
| 2024 SM1 | [Video]() <br> [Slides]() | Yet to be presented |

## WEHI Sharepoint
   > NOTE: Login to WEHI Sharepoint required
   - [Technical Notes](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing?csf=1&web=1&e=5aZswc) (all intakes): A collection of documents grouped by each GMM intake that outlines the project's technical background, development challenges, and solutions.
   - [Workflow diagram](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf) (developed by 2023 SM1): This diagram provides a visual overview of the CEL-Seq2 workflow, this project currently focuses on automating part of the FACS (flow cytometry) stage 
   - [Web application wireframe](https://wehieduau.sharepoint.com/:b:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20Semester%202%20Technical%20Notes/Diagram/Workflow%20Diagram.pdf?csf=1&web=1&e=EQbQQG) (developed by 2023 SM2): A draft mockup of the 2023 SM2 intake's frontend layout for their web application
   - Web Application (developed by 2023-2024 Summer): [Shiny for R codebase](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/Shiny-app/Shiny%20for%20R/app_R_final.R), [Shiny for R demo](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2023%2D2024%20Summer%20Technical%20Notes%2FShiny%20web%2FShiny%20for%20R%2Fapp%5FR%5Ffinal%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview), [Shiny for Python codebase](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/Shiny-app/Shiny%20for%20Python/app_python_final.py) & [Shiny for Python demo](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2023%2D2024%20Summer%20Technical%20Notes%2FShiny%20web%2FShiny%20for%20Python%2Fapp%5Fpython%5Ffinal%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)

## Codebase Essentials
   - [fcslog](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/fcslog) the 1st implementation developed by the 2023 SM2 intake
      - View the [FCSLOG](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/FCSLOG) wiki page
   - [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app) the 2nd implementation developed by the 2023-2024 Summer intake
      - View the [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Shiny%E2%80%90app) wiki page
   - [FCS Test Data](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Data): used to test BOTH this repository's & Marek Cmero's web application for output comparison

## Sister Repository
   - Marek Cmero's [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator) (PRIMARY codebase)
      - View the [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository) wiki page
   - [This](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing) repository is the **SECONDARY** codebase

## Flow Cytometry Software Packages
The following are software packages used in the intern web implementations and the sister repository
- [FlowJo](https://www.flowjo.com/): 
- [fcsparser (PyPI)](https://pypi.org/project/fcsparser/): 
- [FlowCytometryTools (FlowIO)](https://eyurtsev.github.io/FlowCytometryTools/): 
- [FlowKit](https://flowkit.readthedocs.io/en/latest/): 

## Viewing Raw FCS Files
