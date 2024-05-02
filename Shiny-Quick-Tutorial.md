This wiki page contains the following contents:
1. [Acknowledgement](#acknowledgement)
2. [What is Shiny](#what-is-shiny)
3. [Structure of Shiny Web App](#structure-of-shiny-web-app)
4. [Simple Shiny Application](#simple-shiny-application)
5. [Interactive Histogram Application](#interactive-histogram-application)
6. [Play Golf Application](#play-golf-application)
7. [BMI Calculator](#bmi-calculator)
8. [Conclusion](#onclusion)

## Acknowledgement

<img align=left src='https://shiny.posit.co/images/shiny-solo.png' alt='shiny logo' height=30 />

This wiki adopted from [Web Apps in R: Building your First Web Application in R](https://www.youtube.com/playlist?list=PLtqF5YXg7GLkxx_GGXDI_EiAvkhY9olbe) series.

## What is Shiny

Shiny is an R package that enables users to develop interactive web applications directly within R. It is designed to facilitate the creation of web applications for those already familiar with R without the need for extensive web development experience. Shiny applications have many uses, from displaying simple data visualisations to hosting more complex analytical tools. Several extension packages are available to enhance the functionality and appearance of Shiny applications, such as Shiny themes for customising the look and Shiny dashboards for creating dashboards. Once developed, Shiny applications can be deployed on a personal server or hosted on the web via platforms like shinyapps.io, allowing for easy access and sharing.

## Structure of Shiny Web App

The structure of a Shiny R application consists of **3 components**:
### User interface (`ui.R`)

  The User Interface (UI), typically defined in a file named ui.R, is the application's front end. It is responsible for displaying the application to the user and includes elements such as layout, widgets, and aesthetic customisations. The UI gathers input values from the user, ranging from simple text inputs to slider values, and passes these inputs to the server component for processing.

### Server function (`server.R`)

  The Server function, usually contained within server.R, acts as the application's backend. It processes the input values received from the UI, performs calculations or manipulations on these inputs using R, and sends the results back to the UI for display. This function is where the logic of the application is defined, including how it responds to user inputs.

### Communication between UI and Server

The communication between the UI and Server components is a critical aspect of a Shiny application's functionality. This is managed by Shiny's reactive programming model, which automatically updates the output in the UI based on changes in user input. This model allows for a dynamic and interactive user experience, as the application can respond in real-time to user actions.

<img src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/f1dc7d61-e8e9-45d5-800f-2d0ae3d2c3c6" width=800px align=center />

### Additional Features

Shiny also includes features for handling reactivity and output rendering more efficiently, such as `reactive expressions` for caching and reusing calculations, and `render functions` for generating different types of outputs (e.g., tables, plots). These advanced features enable the development of highly responsive and complex applications.

For demos, please visit [Shiny Gallery](https://shiny.posit.co/r/gallery/).

By leveraging R and Shiny, users can create powerful web applications that are both interactive and visually appealing, making data analysis and visualisation more accessible and engaging. Whether for data exploration, educational purposes, or showcasing research findings, Shiny applications offer a versatile platform for sharing insights and engaging with your audience.

## Simple Shiny Application

This basic application demonstrates the core concepts of building and running a Shiny application, showcasing the interaction between UI inputs and server-side processing to produce dynamic web content. This code snippet illustrates the basics of creating a web application using the Shiny package in R. The application enables users to input their given name and surname, which are then concatenated and displayed as output in the application.

Main Components

* User Interface (UI): This is defined with `fluidPage`, incorporates a theme from `shinyThemes`, and is structured with a navbar containing tabs, a sidebar for inputs, and a main panel for output.
* Server Function: Processes inputs and generates outputs. Here, it concatenates the given name and surname.
* Shiny Application Object: Created by combining the UI and server components, making the application ready.

Run the Application:

* Copy the entire code snippet into an R script file (`.R`).
* Make sure you're in the directory containing the script or set the working directory to this location with `setwd("/path/to/directory")`.
* Run the script in R. This can be done in RStudio by clicking the "Run App" button or by sourcing the script file with `source("/path/to/your_script.R")`.


### library dependencies

```{r}
# If you haven't already installed the shiny and shinythemes packages, you can do so by running:
# install.packages("shiny")
# install.packages("shinythemes")
library(shiny)
library(shinythemes)
```

### Define User Interface (UI)

```r
# Define the user interface (UI) of the application
ui <- fluidPage(
    theme = shinytheme("cerulean"),   # Apply the 'cerulean' theme from shinythemes
    navbarPage(
        "My first app",               # Title of the navigation bar (navbar)
        tabPanel(
            "Navbar 1",               # Title of the first tab in the navbar
            sidebarPanel(             # Defines a sidebar panel for inputs
                tags$h3("Input:"),    # Header (h3) in the sidebar indicating the section for input
                # Text input for a given name with an empty default value
                textInput("txt1", "Given Name:", ""),
                # Text input for a surname with an empty default value
                textInput("txt2", "Surname:", "")
            ),
            mainPanel(                # Defines the main panel for output display
                h1("Header 1"),       # Header (h1) at the top of the main panel
                h4("Output 1"),       # Smaller header (h4) indicating the section for output
                # Output display area where the server's text output will be shown
                verbatimTextOutput("txtout")
            )
        ),
        # Additional tabs in the navbar with placeholder content
        tabPanel("Navbar 2", "This panel is intentionally left blank"),
        tabPanel("Navbar 3", "This panel is intentionally left blank")
    )
)
```

This section defines the UI layout using a `fluidPage` with a cerulean theme from `shinythemes`. It includes a navigation bar (`navbarPage`) with three tabs. The first tab contains a sidebar for input (with two text fields for given name and surname) and a main panel for displaying output.

### Define Server Function

```r
# Define the server logic of the application
server <- function(input, output) {
    # Create a reactive text output based on user input
    output$txtout <- renderText({
        # Concatenate the values from the text input fields 'txt1' and 'txt2'
        paste(input$txt1, input$txt2, sep = " ")
    })
}
```

### Create Shiny Application

```r
# Run the application by combining the UI and server components
shinyApp(ui = ui, server = server)
```

Once the application runs, it will open in your default web browser or within an RStudio pane (if using RStudio). You can interact with the application by entering a given name and surname, which will be concatenated and displayed in the output area on the web page.

## Interactive Histogram Application

To create a Shiny app that displays a histogram of air quality data using `ggplot2`, we'll organise the code by splitting it into several files, each dedicated to a specific part of the app. 

### Project Structure

The project will be structured as follows, with each file dedicated to a particular aspect of the application:

```
your_shiny_app/
│
├── app.R           # app.R: Initializes and runs the Shiny app.
│
├── R/              # R/ui.R: Contains the UI definition.
│   ├── ui.R
│   ├── server.R    # R/server.R: Contains the server logic.
│   └── plot.R      # R/plot.R: Contains the plotting logic using ggplot2.
│
└── README.md
```

### Code Snippet

```r
# R/plot.R
library(ggplot2)

generatePlot <- function(data, bins) {
  data <- na.omit(data)  # Remove missing values from the data
  ggplot(data, aes(x = Ozone)) +  # Create a ggplot object for ozone data
    geom_histogram(bins = bins, fill = "#75AADB", color = "black") +  # Add histogram layer
    theme_minimal() +  # Use a minimal theme for the plot
    labs(x = "Ozone Level", y = "Frequency", title = "Histogram of Ozone Levels")  # Add labels
}
```

* Lines 1-2: Load the ggplot2 package and define a function generatePlot that takes a dataset and a number of bins as arguments.
* Line 3: Remove missing values (NAs) from the dataset to prepare for plotting.
* Lines 4-7: Construct the histogram using ggplot2. This includes setting the aesthetic (aes) to use the Ozone column for the x-axis, defining the histogram look with geom_histogram, applying a minimal theme for aesthetic purposes, and labeling the axes and the plot.

```r
# R/server.R
source("R/plot.R")

server <- function(input, output) {
  output$distPlot <- renderPlot({
    bins <- input$bins  # Get the number of bins from the user input
    generatePlot(airquality, bins)  # Call the plotting function with the input value
  })
}
```

* Line 1: Sources the plot.R file, making the generatePlot function available.
* Lines 3-7: Defines the server-side logic for the Shiny app. It uses renderPlot to dynamically create the histogram based on the number of bins specified by the user (input$bins). This input is obtained from the UI slider component.

```r
# R/ui.R
library(shiny)

# Define UI for app
ui <- fluidPage(
  
  titlePanel("Ozone Levels Histogram"),  # App title
  
  sidebarLayout(  # Layout with sidebar and main panel
    
    sidebarPanel(  # Sidebar for inputs
      sliderInput("bins",
                  "Number of bins:",
                  min = 1,
                  max = 50,
                  value = 30)  # Slider input for number of bins
    ),
    
    mainPanel(  # Main panel for displaying outputs
      plotOutput("distPlot")  # Display the histogram plot
    )
  )
)
```

* Line 1: Load the shiny package.
* Lines 3-17: Define the user interface (UI) for the app. It includes:
* A title panel (titlePanel) for the app's title.
* A sidebar layout (sidebarLayout) that contains:
* A sidebar panel (sidebarPanel) with a slider input (sliderInput) that allows the user to select the number of bins for the histogram.
* A main panel (mainPanel) where the histogram (plotOutput) will be displayed.

```r
# app.R
library(shiny)

# Source UI and server components
source("R/ui.R")
source("R/server.R")

# Create Shiny app
shinyApp(ui = ui, server = server)
```

Set up and run the Shiny app. It loads the shiny library, sources the UI and server logic from their respective files, and then initializes the app with shinyApp, specifying the UI and server components.

```r
# Run application via
shiny::runApp()
```

## Play Golf Application

### Project Structure

```
play_golf_app/
│
├── app.R                  # app.R: Initializes and runs the Shiny app.
│
├── R/
│   ├── ui.R               # R/ui.R: Contains the UI definition.
│   ├── server.R           # R/server.R: Contains the server logic.
```

### Code Snippet


```r
# R/ui.R
library(shiny)
library(shinythemes)

# Define UI for app
ui <- fluidPage(theme = shinytheme("united"),
  
  # Page header
  headerPanel('Play Golf?'),
  
  # Sidebar for input parameters
  sidebarPanel(
    HTML("<h3>Input parameters</h3>"),
    selectInput("outlook", label = "Outlook:", 
                choices = list("Sunny" = "sunny", "Overcast" = "overcast", "Rainy" = "rainy"), 
                selected = "Rainy"),
    sliderInput("temperature", "Temperature:",
                min = 64, max = 86,
                value = 70),
    sliderInput("humidity", "Humidity:",
                min = 65, max = 96,
                value = 90),
    selectInput("windy", label = "Windy:", 
                choices = list("Yes" = "TRUE", "No" = "FALSE"), 
                selected = "TRUE"),
    actionButton("submitbutton", "Submit", class = "btn btn-primary")
  ),
  
  # Main panel for displaying output
  mainPanel(
    tags$label(h3('Status/Output')),  # Status/Output Text Box
    verbatimTextOutput('contents'),
    tableOutput('tabledata')  # Prediction results table
  )
)
```

This file defines the user interface of your Shiny app. It determines what the app looks like and contains the elements that the user will interact with.


```r
# R/server.R
# R/server.R
library(shiny)
library(randomForest)
library(RCurl)  # For fetching online data
library(data.table)  # Potentially for data manipulation

# Load data and build model (These steps could also be moved to server.R if dynamic updating is needed)
weather <- read.csv(text = getURL("https://raw.githubusercontent.com/dataprofessor/data/master/weather-weka.csv"))
weather$outlook <- as.factor(weather$outlook)
weather$play <- as.factor(weather$play)

model <- randomForest(play ~ ., data = weather, ntree = 500, mtry = 4, importance = TRUE)

# Server logic
server <- function(input, output, session) {
    
    # Prepare the input data for prediction
    datasetInput <- reactive({  
        # Create a data frame with input values
        df <- data.frame(
            outlook = factor(input$outlook, levels = levels(weather$outlook)),
            temperature = as.numeric(input$temperature),
            humidity = as.numeric(input$humidity),
            windy = as.logical(input$windy)
        )

        return(df)
    })
    
    # Compute and display the prediction
    # Inside server.R, within observeEvent()
    observeEvent(input$submitbutton, {
        test <- datasetInput()
        print(str(weather), str(test))
        # Now predict
        prediction <- tryCatch({
            predict(model, newdata = test)
        }, error = function(e) {
            print(e)
        })
        probabilities <- tryCatch({
            predict(model, newdata = test, type = "prob")
        }, error = function(e) {
            data.frame(Yes = NA, No = NA)
        })
        
        output$contents <- renderPrint({ "Calculation complete." })
        output$tabledata <- renderTable({
            if (is.na(prediction)) {
                data.frame(Prediction = "Error: Prediction not possible with provided input")
            } else {
                data.frame(Prediction = prediction, Probabilities = round(probabilities, 3))
            }
        })
    })
    
}

```

This file contains the server logic of your Shiny app. It defines how the app responds to user inputs and computes the outputs.

```r
# app.R
library(shiny)
# Assuming 'ui.R' and 'server.R' are in the same directory as 'app.R'
source("ui.R")
source("server.R")

# Load data and build model (These steps could also be moved to server.R if dynamic updating is needed)
weather <- read.csv(text = getURL("https://raw.githubusercontent.com/dataprofessor/data/master/weather-weka.csv"))
model <- randomForest(play ~ ., data = weather, ntree = 500, mtry = 4, importance = TRUE)

# Run the application
shinyApp(ui = ui, server = server)
```

It serves as the main script to run the app, sourcing the UI and server scripts. It also includes the steps to load the data and train the model. Depending on the application's needs, you might choose to load and train the model directly within the server.R to keep the model up-to-date or handle dynamic datasets.



## BMI Calculator

This Shiny application demonstrates how to build and run a simple web application using the Shiny package in R. The application allows users to input their height and weight, calculates their Body Mass Index (BMI), and displays the result. This example showcases the interaction between UI inputs and server-side processing to produce dynamic web content.

### Code Snippet

```r
# ui.R
ui <- fluidPage(
    theme = shinytheme("united"),
    navbarPage("BMI Calculator:",
        tabPanel("Home",
            sidebarPanel(
                HTML("<h3>Input parameters</h3>"),
                sliderInput("height", "Height", value = 175, min = 40, max = 250),
                sliderInput("weight", "Weight", value = 70, min = 20, max = 100),
                actionButton("submitbutton", "Submit", class = "btn btn-primary")
            ),
            mainPanel(
                tags$label(h3('Status/Output')),
                verbatimTextOutput('contents'),
                tableOutput('tabledata')
            )
        ),
        tabPanel("About",
            titlePanel("About"),
            div(includeMarkdown("about.md"), align="justify")
        )
    )
)
```

```
# server.R
server <- function(input, output, session) {
    datasetInput <- reactive({
        bmi <- input$weight / ((input$height/100) ^ 2)
        bmi <- data.frame(BMI = bmi)
    })
    
    output$contents <- renderPrint({
        if (input$submitbutton > 0) {
            isolate("Calculation complete.")
        } else {
            "Server is ready for calculation."
        }
    })
    
    output$tabledata <- renderTable({
        if (input$submitbutton > 0) {
            isolate(datasetInput())
        }
    })
}
```

```
# Create Shiny Application
shinyApp(ui = ui, server = server)
```


## Conclusion


Shiny by RStudio makes it extraordinarily simple for R users to turn analyses into interactive web applications that anyone can use. Much of the complexity involved in web development is abstracted away, allowing you to focus on the functionality of your application rather than the underlying technology. The process is akin to assembling a set of Lego blocks: you select the necessary components, configure them to handle the data and user inputs correctly, and assemble them to build your application. Each part, from input handlers to reactive expressions and output renderers, is designed to work seamlessly together, ensuring that your script executes the intended tasks efficiently.

With Shiny, the intricacy of web development is reduced to straightforward R scripting. Whether it's constructing the UI with `fluidPage` and various layout functions, processing user inputs with `reactive` expressions, or generating outputs with `render` functions, the development process is intuitive and accessible. Shiny even simplifies deploying and sharing your applications, offering options for hosting on a personal server or the web via platforms like shinyapps.io.

For those new to Shiny, the package's comprehensive [gallery](https://shiny.rstudio.com/gallery/) is an invaluable resource, showcasing a wide range of applications with source code to learn from. The [Shiny User's Guide](https://shiny.rstudio.com/articles/) provides detailed documentation and tutorials to help you get started and advance your skills.

Shiny empowers R users to build and share web applications with minimal fuss. By abstracting away the complexities of web programming, you can concentrate on what you do best: analysing data and building interactive tools to explore those analyses. The simplicity of piecing together the components of your application, much like building with Lego, makes Shiny a powerful tool in your data science toolkit. For further exploration and information, visit the [Shiny Dev Center](https://shiny.rstudio.com/tutorial/) where you can find extensive tutorials, articles, and examples to guide you through building Shiny applications.
