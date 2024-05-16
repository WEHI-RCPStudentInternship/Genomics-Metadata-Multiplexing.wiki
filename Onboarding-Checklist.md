To get started with the GMM project, please familiarise yourself with the following resources:
1. [GMM Concepts](#gmm-concepts)
2. [Intake Presentations](#intake-presentations)
3. [WEHI Sharepoint](#wehi-sharepoint)
4. [Codebase Essentials](#codebase-essentials)
5. [Sister Repository](#sister-repository)
6. [Flow Cytometry Software Packages](#flow-cytometry-software-packages)
7. [Viewing Raw FCS Files](#viewing-raw-fcs-files)

## GMM Concepts
- [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space): Explains this project's context, objectives and future
- [Dictionary](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Dictionary): A comprehensive list of definitions to help onboarders learn about the project while watching past presentations
- [Flow Cytometry Basics](https://www.youtube.com/watch?v=ZSF6QFofUts): Important as FACS is an application of flow cytometry

## Intake Presentations
A complete overview of the contributions of past intakes.
| Intake | Presentations | Key Takeaways |
|:--------|:--------|:---------------|
| 2022 SM2 | [Video](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2F2022%20Semester%202%20%20Technical%20Notes%2FRecordings%2FStudent%20Presentation%2FSemester%20Summer%202022%2D2023%20Nan%2C%20Yujean%2C%20Luke%2C%20Christopher%20Student%20Presentations%2D20230309%5F120355%2DMeeting%20Recording%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2022%20Semester%202%20%20Technical%20Notes/Presentations/general%20presentation.pptx?d=w21df1fb16025419499e0b82385007d12&csf=1&web=1&e=DQPQiJ) | - Provided the first mockup of the CEL-Seq2 workflow with brief explanations <br> - Attempted to automate the recording of Index Primer files via voice assistant|
| 2023 SM1 | [Video](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2FFInal%20Presentation%20%2D%20Semester%201%202023%20%2D%20Genomics%20Metadata%20Multiplexing%20%2D%20Ian%20Lee%2C%20Junwei%20Liang%2C%20Jiayuan%20Liu%2D20230629%5F140435%2DMeeting%20Recording%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/_layouts/15/Doc.aspx?sourcedoc=%7B30ACDBAE-D620-42C3-97D4-50D2201052A4%7D&file=Final%20Presentation%20Genomics%20Metadata%20Multiplexing.pptx&action=edit&mobileredirect=true) | - Improved the initial  CEL-Seq2 workflow mockup to generate a comprehensive workflow diagram that helped identify points for software automation <br> - Created a database schema that highlights the relationship between the samples, wells, plates & FACS data <br> - Identified the need for automating the FCS & primer index manual merge process |
| 2023 SM2 | [Video](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Metadata%20Multiplexing%2FFinal%20Presentation%20%2D%20Semester%202%202023%20%2D%20Genomics%20Metadata%20Multiplexing%2D20231017%5F150540%2DMeeting%20Recording%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview) | - Created 1st implementation of web application called [fcslog](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/FCSLOG) <br> - Found their implementation of a parser to produce a different result to FlowJo <br> - Researched potential causes for differences in output |
| 2023-2024 Summer | [Video](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/Final%20Presentation%20Summer%202023%202024%20GMM.mp4?csf=1&web=1&e=QWChPd) <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20-%202024%20Summer%20Technical%20Notes/Final%20Presentation.pptx?d=wcb4c4e99ea554a9485e22c62a45c5bac&csf=1&web=1&e=ZxcRQ4) <br> [Summary](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023%20-%202024%20Summer%20Technical%20Notes/Student%20Internship%20Program%20One%20Page%20Summary%20(Genomics%20Metadata%20Multiplexing).docx?d=w08cff4fd371543c6aa77bd7031746cbc&csf=1&web=1&e=t9j4WT) | - Created 2nd implmentation of the web application called [shiny_app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/shiny_app) <br> - Implementation merges FCS files together, but not with the index primer file<br> - Could not deploy web application to WEHI servers due to software restrictions |
| 2024 SM1 | [Video]() <br> [Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2024%20Semester%201%20Technical%20Notes/Presentation/GMM%20Final%20Presentation.pptx?d=w2129f32c59be4d2cb48a3bfc5b7b2118&csf=1&web=1&e=i6mgi8) | Yet to be presented |

## WEHI Sharepoint
   > NOTE: Login to WEHI Sharepoint required
   - [Technical Notes](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing?csf=1&web=1&e=5aZswc) (all intakes): A collection of documents grouped by each GMM intake that outlines the project's technical background, development challenges, and solutions.
   - [Workflow diagram](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf) (developed by 2023 SM1): This diagram provides a visual overview of the CEL-Seq2 workflow, this project currently focuses on automating part of the FACS (flow cytometry) stage

## Codebase Essentials
- [`fcslog`](https://wehieduau.sharepoint.com/:u:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Code.zip?csf=1&web=1&e=MuqvG0) the 1st implementation developed by the 2023 SM2 intake
    - View the [FCSLOG](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/FCSLOG) wiki page
- [`shiny_app`](https://wehieduau.sharepoint.com/:u:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Code.zip?csf=1&web=1&e=MuqvG0) the 2nd implementation developed by the 2023-2024 Summer intake
    - View the [shiny_app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/shiny_app) wiki page
- [`Sample Data`](https://wehieduau.sharepoint.com/:u:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Code.zip?csf=1&web=1&e=MuqvG0): a collection of FCS, Primer Index (.xlsx) files, templates, and more used by past intakes
  
## Sister Repository
- Marek Cmero's [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator) (PRIMARY codebase)
- View the [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository) wiki page

## Flow Cytometry Software Packages
The following are software packages used in the intern web implementations and the sister repository
- [FlowJo](https://www.flowjo.com/), [FlowCytometryTools (FlowIO)](https://eyurtsev.github.io/FlowCytometryTools/), and [FlowKit](https://flowkit.readthedocs.io/en/latest/) are software tools used for single-cell flow cytometry data analysis
- [FCSParser (PyPI)](https://pypi.org/project/fcsparser/) is a Python package that reads FCS files

## Viewing Raw FCS Files
1. Install the preferred flow cytometry analysis software on your computer e.g. FlowJo or Flowkit.
2. Open the software and import the FCS file(s) you want to view.
3. Explore the data using the software's visualisation and analysis tools.
4. Save and export your analysis results as needed.
