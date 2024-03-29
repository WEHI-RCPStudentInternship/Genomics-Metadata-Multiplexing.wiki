# Welcome to the Genomics-Metadata-Multiplexing (GMM) Wiki

## Overview

The GMM project at WEHI is tasked with automating processes within the [CEL-Seq2 workflow](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/files/13985195/GMM.Workflow.Diagram.Ver.3.0.pdf) via web applications. CEL-Seq2 is a single-cell RNA sequencing protocol used by researchers at WEHI.

Within the CEL-Seq2 workflow, there exists a step known as cell sorting. WEHI uses Fluorescent Activated Cell Sorting (FACS), an application of [flow cytometry](https://www.youtube.com/watch?v=ZSF6QFofUts&ab_channel=Henrik%27sLab), via a machine that both sorts the cells & records flow cytometry metadata in the form of FCS (Flow Cytometry Standard) files. These FCS files are then analysed through an application called [FlowJo](https://www.flowjo.com/).

These FCS files are then MANUALLY combined with a Index Primer file/spreadsheet (prepared several days before the FACS process by researchers) to produce an experiment spreadsheet. The experiment spreadsheet & the sorted samples are then used in the next step of the CEL-Seq2 workflow.

The GMM project aims to implement a web application that AUTOMATES the aforementioned merge process between FCS files & the Index Primer file/spreadsheet. This web application is then deployed onto WEHI servers via R Shiny or Ondemand for researchers to use anytime.

For more information on the project's implementation, benefits & intended outcome, please visit the [Overview of Domain](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Overview-of-Domain) wiki page.

## Current Objectives

The project's transition to Shiny/R aims to:
- **Leverage R's Rich Ecosystem**: Utilize the extensive packages and tools available in R for statistical analysis and visualisation.
- **Enhance User Experience**: Improve the web application's interface and functionality, making it more intuitive for researchers.
- **Streamline Development**: Simplify the codebase and maintenance by leveraging the native R support in Shiny.

## Wiki Pages:
1. [Onboarding Checklist](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Onboarding-Checklist): a collection of resources that WEHI research software engineer interns & contributors MUST familiarise themselves with before contributing to the project
2. [Overview of the Domain](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Overview-of-Domain): Gives a high level overview of the project's purpose, benefits & intended outcome
3. [Dictionary](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Dictionary): A collection of GMM jargon to help familiarise oneself with the project
4. [Contributors](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Contributors): A list of people who were or currently involved in the project
