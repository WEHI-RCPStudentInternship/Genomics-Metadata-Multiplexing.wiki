This wiki page contains the following contents:
1. [Description](#description)

## Description
```Shiny-app``` is the official name of the 2023-2024 Summer intake's **PARTIAL** implementation of the web application outlined in the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#web-application) wiki page. The codebase is found under the [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app) directory and has 2 implementations:
- The first was written in [Flask API (Python)](https://flask.palletsprojects.com/en/3.0.x/), and found within the [Shiny for Python](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app/Shiny%20for%20Python) sub-directory 
- The second was written in [R Shiny](https://www.rdocumentation.org/packages/shiny/versions/1.8.1.1), and found within the [Shiny for R](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/Shiny-app/Shiny%20for%20R) sub-directory. 

The 2 implementations convert FCS files into CSV files.

It is important to note that **BOTH** implementations output the same values given the same data. Furthermore, this implementation is considered **PARTIAL** as although it merges multiple FCS files together, it does **NOT** merge the Index Primer files that is needed to produce the Experiement spreadsheet.

Before the development of the FCS merge app, an analysis into the differences between flow cytometry tools such as [FlowJo](https://www.flowjo.com/), [FCSParser](https://pypi.org/project/fcsparser/), [FlowCytometryTools (FlowIO)](https://eyurtsev.github.io/FlowCytometryTools/) and [FlowKit](https://flowkit.readthedocs.io/en/latest/) was conducted to ascertain which software package was best suited to help in the FCS merge process. Naturally, this analysis will form a part of this wiki page.

Useful resources related to this codebase:
- [2023-2024 Summer Presentation](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Summer%20Technical%20Notes?csf=1&web=1&e=mrHFuX)
- [2023-2024 Summer Presentation Slides](https://wehieduau.sharepoint.com/:p:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/2023-2024%20Summer%20Technical%20Notes/Final%20Presentation.pptx?d=wcb4c4e99ea554a9485e22c62a45c5bac&csf=1&web=1&e=AQTtAe)
- [2023-2024 Summer Technical Notes](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Genomics%20Metadata%20Multiplexing/Final%20Presentation%20Summer%202023%202024%20GMM.mp4?csf=1&web=1&e=LarPbk&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)