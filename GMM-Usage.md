This guide provides step-by-step instructions for running the [GMM](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/wiki/GMM) Shiny application on the Milton OnDemand server and locally on your machine. This wiki page contains the following contents:
1. [Running on Milton OnDemand Server / Milton Desktop](#running-on-milton-ondemand-server--milton-desktop)
2. [Running the Application Locally](#running-the-application-locally)
3. [Conclusion](#conclusion)

## Running on Milton OnDemand Server / Milton Desktop

For Milton Desktop Configuration:
![image](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/776305b2-2e36-4605-a20c-c6fb33b796fe)

![image](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/504bc607-3870-4dd0-836a-034d8b006a4c)

Follow these steps to run the app:

```bash
# clone the latest repository
git clone https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing.git gmm
```

```bash
# go to project working directory
cd ./gmm
```

```bash
# load python and R module
module load python/3.9.17
module load R/4.3.2
```

```bash
# open R console
R
```

```R
# run app.R
source("app.R")
```

`app.R` will run `setup.R` to config all develop environment including config R virtual environment and download required packages.

The prompt will ask user input for running the project, please select `YES` for download or project configuration.

It might pops a prompt ask for CRAN download location, please select Australia (option 3).

After installation, the application will open in http://127.0.0.1/[port], you should see this console output `Listening on http://127.0.0.1:[port]`.

> IF MISSING PACKAGE ISSUE HAPPENS, please download packages use the following line:

```R
install.packages("renv")  # you can try re-run app.R after intall renv

# if problem still exist, install all dependencies manually
install.packages(c("shiny", "shinyjs", "shinythemes", "shinycssloaders", "shinyalert", "DT", "articulate"))
```

![image](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/3b2f3da5-849c-4891-abca-197dab91d5f7)


## Running the Application Locally

To run the application locally, you can use RStudio or the R console. Here are the steps for both methods:

### Using RStudio

1. **Open RStudio**: Start RStudio on your local machine.
2. **Open the `app.R` Script**: Go to `File` > `Open File` and navigate to the location of your `app.R` script.
3. **Run the App**: Click the 'Run App' button in the RStudio interface to start the application.

### Using R Console

1. **Start the R Console**: Open the R console on your machine.
2. **Run the App**: Execute the following command in the R console to start the application:

    ```r
    shiny::runApp()
    ```

### Using R Terminal

Alternatively, you can use the terminal to run the application:

1. **Navigate to the App Directory**: Use the `cd` command to navigate to the directory containing your `app.R` script.
2. **Run the App**: Execute the `app.R` script using RScript:

    ```r
    RScript app.R
    ```

## Conclusion

Following these steps should allow you to run the Genomics Metadata Multiplexing Shiny application both on the Milton OnDemand server and locally on your machine. If you encounter any issues, ensure all prerequisites are correctly installed and that you have the latest version of the application code.
