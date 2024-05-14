This wiki page contains the following contents:
1. [Description](#description)
2. [Features](#features)
3. [Dependencies](#dependencies)
4. [Architecture](#architecture)
5. [Usage](#usage)
6. [Testing](#testing)
7. [Deployment](#deployment)

## Description
`GMM` is the official name of the web implementation kickstarted by the 2024 semester 1 intake. The codebase can be found [here](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing).

The specifications for the web application can be found in the [Problem Space](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Problem-Space#web-application) wiki page.

This implementation was written in R Shiny to set up the web environment, and Python which handles the FACS merge logic. For more information on the technologies used, visit the [Dependencies](#dependencies) section.

## Features
- Easy to use interface which only requires a folder upload, a processing and download buttons
- Readily to use on WEHI's Milton HPC Ondemand's R Shiny servers
- Output preview upon clicking process button
- Ability to download output into multiple formats including CSV, TSV and excel
- Popup image guides for what the input files should look like

## Dependencies

### Dev environment

Please use unix/linux based environment for development. For Windows user, please setup a Windows Sub-Linux (WSL) environment.

#### R Version: `4.3.2`

Please ensure to download the correct R version for future development. You can download it from the official CRAN website here: https://cran.r-project.org/bin/macosx/.

#### Python Version: `3.6.8`

For setting up the Python development environment, it is recommended to use `virtualenv` or `conda`. These tools help in creating isolated Python environments, ensuring that projects have their own dependencies, regardless of what dependencies every other project has.

### Sister Repository
We would like to acknowledge WEHI Senior Research Officer Marek Cmero, who wrote the Python script that merges the FACS files together. The relevant file is `operations.py` which can be found at [his repository](https://github.com/WEHIGenomicsRnD/celseq-sample-sheet-generator), and this repository under the [scripts](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/scripts) directory. For   more information, visit the [Sister Repository](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/Sister-Repository) wiki page.

## Architecture
<a title="click for full image" href="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/gmm_architecture.png">
    <img width="800" alt="Diagram of application architecture" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/blob/main/markdown_assets/gmm_images/gmm_architecture.png">
</a>


## Usage
Refer to the [GMM Usage](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM-Deployment) wiki page for installing R and RStudio and running the app.

## Testing
Refer to the [GMM Testing](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM-Testing) wiki page for more information.

## Deployment
Refer to the [GMM Deployment](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM-Deployment) wiki page for more information.
