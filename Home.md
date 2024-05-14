Welcome to the Genomics-Metadata-Multiplexing (GMM) wiki.

This wiki page contains the following contents:
1. [Overview](#overview): A brief explanation on the context of this project
2. [Sister Repository](#sister-repository): The repository to use the merge logic from
3. [Future Work](#future-work): Tasks to be completed by future intakes
4. [Essential Wiki Pages](#essential-wiki-pages): The other **must read** wiki pages

If needed, please consult the official GMM's [WEHI Research Computing Platform](https://wehi-researchcomputing.github.io/student-genomics-metadata.html) and [FAQ](https://wehi-researchcomputing.github.io/faq) pages.

## Overview

The GMM project at WEHI is tasked with automating processes within the [CEL-Seq2 workflow](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf) via web applications. CEL-Seq2 is a single-cell RNA sequencing protocol used by researchers at WEHI.

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/cel_seq2_steps.png">
    <img width="800" alt="CEL-Seq2 Workflow" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/cel_seq2_steps.png">
</a>

Within the CEL-Seq2 workflow, there exists a step known as cell sorting. WEHI uses Fluorescent Activated Cell Sorting (FACS), an application of [flow cytometry](https://www.youtube.com/watch?v=ZSF6QFofUts&ab_channel=Henrik%27sLab), via a machine that both sorts the cells & records flow cytometry metadata in the form of FCS (Flow Cytometry Standard) files. The FCS files are then analysed & processed through an application called [FlowJo](https://www.flowjo.com/).

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/facs_workflow.png">
    <img width="600" alt="FACS workflow diagram" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/facs_workflow.png">
</a>

These FCS files are then **MANUALLY** combined with a Index Primer file/spreadsheet (prepared several days before the FACS process by researchers) to produce an experiment spreadsheet. The experiment spreadsheet & the sorted samples are then used in the next step of the CEL-Seq2 workflow.

<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/facs_file_merge.png">
    <img width="300" alt="FACS file merge diagram" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/facs_file_merge.png">
</a>

The GMM project aims to implement a web application that **AUTOMATES** the aforementioned merge process between FCS files & the Index Primer file/spreadsheet. This web application is to then be deployed onto WEHI's Milton HPC Ondemand platform via internal R Shiny servers for researchers to use anytime.

For more information on the project's implementation, benefits & future, please visit the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space) wiki page.

> The [current implementation](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM) was kickstarted by the 2024 semester 1 intake. The corresponding codebase can be found [here](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing).

## Sister Repository

Another repository that was concurrently developed alongside the 2023-2024 Summer Intake being: [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator). This was developed by Marek Cmero, a Senior Research Officer at WEHI.

> IMPORTANT: Due to a shift in the GMM project's vision, the FACS merge logic (i.e. [`operations.py`](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator/blob/main/operations.py)) implemented as part of Marek Cmero's repository, will be used to kickstart the 2024 semester 1 intake's implementation.

For more information, visit the [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository) wiki page.

## Future Work

- [ ] 1. Review and update the [CEL-Seq2 workflow diagram](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf)
- [ ] 2. Fix bugs in Marek Cmero's [FACS file merge logic](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/scripts/operations.py)
- [ ] 3. Conduct more extensive testing via real FACS files

## Essential Wiki Pages
Before contributing to this project please read and understand the following wiki pages:
1. [Onboarding Checklist](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Onboarding-Checklist): a collection of resources that WEHI research software engineer interns & contributors MUST familiarise themselves with before contributing to the project
2. [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space): Gives a high level overview of the project's purpose, benefits & intended outcome
3. [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository): Information about the web application's features
4. [GMM](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM): Contains information about the implementation kickstarted by the 2024 SM1 intake
5. [Contributors](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Contributors): A list of people who were or currently involved in the project
