## Step 1: Install R and RStudio

Before development, make sure you install the latest `R` and `RStudio`. FYI you can download from here:
- [Comprehensive R Archive Network (CRAN)](https://cran.r-project.org/).
- [RStudio download page](https://www.rstudio.com/products/rstudio/download/).

## Step 2: Setup Working Directory

1. Open RStudio.
2. Go to `Session` > `Set Working Directory` > `Choose Directory...`, or use `setwd()` command.
3. Select the directory you wish to use for your R development work.

You should navigation your environment under `~/Genomics-Metadata-Multiplexing/gmm`.

## Step 3: Use renv to Restore the Development Environment

**Install renv Package:**

If you haven't installed `renv` yet, you can do so by running in `R console`:

```r
install.packages("renv")
```

**Restore the Environment:**

1. Open an R session in RStudio.
2. Ensure you are in the project directory that contains the `renv.lock` file.
3. Run the following command in the R console:

```r
renv::restore()
```

This will start the process of restoring the packages as specified in your `renv.lock` file, ensuring that you have the correct versions of packages that were used in the development environment.

If there is no activated project, please select the option: `1. Activate the project and use the project library`.

## Step 4: Running the Code

**Run `app.R`:**

1. In RStudio, open the file `app.R`. This should be located in your working directory.
2. Press the `Run App` button if you're using Shiny, or use the following command in the console to run it:

```r
source("app.R")
```

**Important Note:**

Running any other files directly (other than `app.R`) will result in errors, as `app.R` is set as the main file that initialises and runs the application or analysis.

By following these steps, you should now have a fully functional R development environment, with all necessary packages installed and ready to run your main code file, `app.R`.