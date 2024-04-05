Welcome to the Genomics-Metadata-Multiplexing (GMM) wiki.

This wiki page contains the following contents:
1. [Overview](#overview): A brief explanation on the context of this project
2. [Sister Repository](#sister-repository): The repository to be deployed to WEHI servers
3. [Current Objectives](#current-objectives): A list of the remaining tasks
4. [Essential Wiki Pages](#essential-wiki-pages): The other **must read** wiki pages

If needed, please consult the official GMM's [WEHI Research Computing Platform](https://wehi-researchcomputing.github.io/student-genomics-metadata.html) & [FAQ](https://wehi-researchcomputing.github.io/faq) pages.

For development, visit the GMM **(SECONDARY)** [codebase](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing).
> NOTE: This repository was developed by WEHI's research software engineer interns & open source contributors.

## Overview

The GMM project at WEHI is tasked with automating processes within the [CEL-Seq2 workflow](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf) via web applications. CEL-Seq2 is a single-cell RNA sequencing protocol used by researchers at WEHI.

Within the CEL-Seq2 workflow, there exists a step known as cell sorting. WEHI uses Fluorescent Activated Cell Sorting (FACS), an application of [flow cytometry](https://www.youtube.com/watch?v=ZSF6QFofUts&ab_channel=Henrik%27sLab), via a machine that both sorts the cells & records flow cytometry metadata in the form of FCS (Flow Cytometry Standard) files. The FCS files are then analysed & processed through an application called [FlowJo](https://www.flowjo.com/).

These FCS files are then **MANUALLY** combined with a Index Primer file/spreadsheet (prepared several days before the FACS process by researchers) to produce an experiment spreadsheet. The experiment spreadsheet & the sorted samples are then used in the next step of the CEL-Seq2 workflow.

The GMM project aims to implement a web application that **AUTOMATES** the aforementioned merge process between FCS files & the Index Primer file/spreadsheet. This web application is then deployed onto WEHI servers via R Shiny or Ondemand for researchers to use anytime.

For more information on the project's implementation, benefits & future, please visit the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space) wiki page.

## Sister Repository

Another repository, [celseq-sample-sheet-generator](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator), was concurrently developed by Marek Cmero, a Senior Research Officer at WEHI.

> IMPORTANT: Due to shift in the GMM project's vision, Marek Cmero's repository will serve as the **PRIMARY** codebase for developing and deploying the web application onto WEHI servers. To understand why, please read [The Future Of This Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#the-future-of-this-repository) section within the Problem Space wiki page.

This repository exists as [**testbed**](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Testing-Infrastructure) for comparing the output of Marek Cmero's FCS merge application.

Upon completion of testing, all interns & open source contributors are instructed to continue the deployment process on Marek Cmero's repository under the [```gmm```]() branch.

For more information, visit the [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository) wiki page.

## Current Objectives
- [ ] 1. Reorganise the current codebase by separating [FCSLOG](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/FCSLOG) and [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Shiny%E2%80%90app) implementations
- [ ] 2. Add README.md files specifically for test data, and if possible find more FCS and Index Primer Test
- [ ] 3. Set up [testing infrastructure](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Testing-Infrastructure)
- [ ] 4. Test and report the output of this and Marek Cmero's web application
- [ ] 5. [Deploy](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Deployment-Overhaul) Marek Cmero's web application onto WEHI's server

## Essential Wiki Pages
1. [Onboarding Checklist](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Onboarding-Checklist): a collection of resources that WEHI research software engineer interns & contributors MUST familiarise themselves with before contributing to the project
2. [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space): Gives a high level overview of the project's purpose, benefits & intended outcome
3. [Dictionary](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Dictionary): A collection of GMM jargon to help familiarise oneself with the project
4. [FCSLOG](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/FCSLOG): Documentation for 1st attempt of the web application developed by the 2023 SM2 Intake
5. [Shiny-app](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Shiny%E2%80%90app): Documentation for 2nd attempt of the web application developed by the 2023-2024 Summer Intake
8. [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository): Information about the web application's features
7. [Testing Infrastructure](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Testing-Infrastructure): Contains details about the logic used to compare this repository's & Marek Cmero's FCS merge application output, alongside the relevant findings
8. [Deployment Overhaul](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Deployment-Overhaul): Contains details about how the sister repository will be redeployed onto WEHI servers
8. [Contributors](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Contributors): A list of people who were or currently involved in the project
