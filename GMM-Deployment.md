This guide outlines the steps to access and set up the [GMM](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM) application using RStudio on OnDemand. This following steps are:
1. [Login to OnDemand](#1-login-to-ondemand)
2. [Open RStudio and Install Dependencies](#2-open-rstudio-and-install-dependencies)
3. [Clone Code Repository and Download Dependencies](#3-clone-code-repository-and-download-dependencies)
4. [Configure and Launch ShinyApp](#4-configure-and-launch-shinyapp)

## 1. Login to OnDemand

First, navigate to the OnDemand login page and enter your credentials to log in.

![Login Page](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/744759b6-7d12-4f1b-b9d0-a5fbb4820f6e)

## 2. Open RStudio and Install Dependencies

### 2.1 Select RStudio Latest Version

From the OnDemand dashboard, select the latest version of RStudio.

![Select RStudio](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/a43cb31a-20d5-477e-a122-c2b5fb5b03f0)

### 2.2 Configure RStudio

Configure RStudio with the default settings, ensuring that the R version is set to 4.2.3. For runtime hours, CPUs, and Memory configuration, set these to 1 as we only need RStudio to install dependencies.

![Configure RStudio](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/b3cb17e7-9d9a-4d0f-96f5-47991bf251f6)

### 2.3 Launch RStudio

Click the `Launch` button to start RStudio.

![Launch RStudio](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/bbbd25a1-a5bc-4b47-8413-cb599ae66835)

### 2.4 Connect to RStudio Server

Once RStudio is ready, click on `Connect to RStudio Server`. A new browser tab will open.

![Connect to RStudio Server](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/9268346a-d412-4ec9-9df5-64091be8d082)

## 3. Clone Code Repository and Download Dependencies

### 3.1 Clone Code from GitHub

Select the Terminal in RStudio and enter the following command to clone the repository:

```bash
git clone https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing.git gmm
```

You should now see a `gmm` folder in the file browser.

![](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/27c056bd-6b4e-4b4a-b6a2-7b06f76ddb0d)

Navigate to the `gmm` folder and pull the `ShinyServer` content:

```bash
cd gmm
git pull origin shinyServer
```

Set this folder as the working directory.

![](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/e91e333e-e466-46b8-b4d7-6dcb73622b10)

### 3.2 Install R Dependencies

Open `setup.R` and run the script to install the required R dependencies.

![](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/8d65cdc6-2b66-4d5d-88e9-fae4846c4d7d)

You can click the source button or use the command line:

```r
source("~/gmm/setup.R")
```

## 4. Configure and Launch ShinyApp

### Open Shiny App Configuration

Navigate to the Shiny App configuration section.

![](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/29a42969-0746-4496-9263-34d22692507b)

Configure the Shiny App with the following settings:
- Partition: interactive
- R Version: `4.2.3`
- #CPU: `4`
- Memory: `8GB`
- Runtime hours: `24`
- Shiny App directory: Select the `gmm` folder

Click `launch` and wait for the app to start. Once launched, you will see the following page:

![](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/0926eb82-3b32-4dba-8d96-19141822f186)

Finally, click `Connect to Shiny App` to access the application.

![](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/791863f5-62d4-463b-af2f-f2632ec20b00)

This documentation has been updated for clarity and thoroughness, ensuring users can follow the steps to set up and launch the Genomics Metadata Multiplexing project successfully.