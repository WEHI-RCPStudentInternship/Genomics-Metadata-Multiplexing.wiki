1. Login OnDemand

<img width="1061" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/744759b6-7d12-4f1b-b9d0-a5fbb4820f6e">

2. Open RStudio and install dependencies
2.1 Select RStudio Latest

<img width="240" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/a43cb31a-20d5-477e-a122-c2b5fb5b03f0">

2.2 Config RStudio (use default setting)

> Please make sure:
> - R Version = 4.2.3

For runtime hours, CPUs and Memory configuration, you can set this for 1 since we only need this RStudio to install dependencies.

<img width="1061" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/b3cb17e7-9d9a-4d0f-96f5-47991bf251f6">

2.3 Click Launch

<img width="439" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/bbbd25a1-a5bc-4b47-8413-cb599ae66835">

2.4 Open RStudio when it's ready

Click `Connect to RStudio Server`

<img width="1061" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/9268346a-d412-4ec9-9df5-64091be8d082">

After that, your browser will pop up a new tab.

<img width="1061" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/b4effef5-d244-4baf-96e2-4c132d8ca204">


3. Clone Code Repository and download dependencies

3.1 Clone Code from GitHub

Select Terminal

<img width="599" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/ecb4de4d-7288-4cba-a008-93421c56e1f3">

Enter the following command

```bash
git clone https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing.git gmm
```

You should see a gmm folder in the file browser.

<img width="393" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/27c056bd-6b4e-4b4a-b6a2-7b06f76ddb0d">

Go to `gmm` folder and **Pull `ShinServer` content,**

```bash
cd gmm
git pull origin shinyServer
```

Open gmm and set this folder as working directory.

<img width="408" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/e91e333e-e466-46b8-b4d7-6dcb73622b10">

Click `Set As Working Directory`. 

Or the command

```bash
setwd("~/gmm")
```

3.2 Install R dependencies

Open `setup.R` and run the script.

<img width="1061" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/8d65cdc6-2b66-4d5d-88e9-fae4846c4d7d">

You can click the source button or use the command line.

<img width="225" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/c5dfb1f9-1efc-4a27-b2c5-fe6cde6f26d9">

```r
source("~/gmm/setup.R")
```

4. Config and Launch ShinyApp

Open Shiny App

<img width="211" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/29a42969-0746-4496-9263-34d22692507b">

Tune the Shiny App

> Partition: interactive
> R Version: 4.2.3
> #CPU: 4
> Memory: 8
> Runtime hours: 24
> Shiny App directory: [SELECT gmm folder]


<img width="1061" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/59ea8950-db7e-43d8-a08d-047362c7360e">

After that, click launch and wait for app launch.

Now you should have the following page.

<img width="1061" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/0926eb82-3b32-4dba-8d96-19141822f186">
 
Click the `Connect to Shiny App`

<img width="1673" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/791863f5-62d4-463b-af2f-f2632ec20b00">