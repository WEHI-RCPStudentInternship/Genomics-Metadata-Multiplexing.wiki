# Setup Guide for Running the Genomics Metadata Multiplexing Shiny App

This guide provides step-by-step instructions for running the Genomics Metadata Multiplexing (GMM) Shiny application on the Milton OnDemand server and locally on your machine.

## Prerequisites

Before proceeding, ensure you have the following prerequisites installed on your system:

- **Git**: For cloning the repository.
- **R**: The application is built in R, so ensure you have R installed.
- **RStudio** (Optional): For a more user-friendly experience running the app locally.

## Running on Milton OnDemand Server

Follow these steps to run the app on the Milton OnDemand server:

1. **Load Python Module**: The application requires Python for certain operations. Load the Python module using the command:

    ```bash
    module load python/3.9.17
    ```

2. **Clone the Repository**: Use Git to clone the GMM repository to your workspace on the server:

    ```bash
    git clone https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing.git gmm
    ```

3. **Change Working Directory**: Navigate to the cloned repository directory:

    ```bash
    cd ./gmm
    ```

4. **Run the App**: Use RScript to run the `app.R` script. The script includes embedded environment configuration in `R/setup.R`, which installs all necessary packages based on user input:

    ```bash
    RScript app.R
    ```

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
