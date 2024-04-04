<img align=left src='https://shiny.posit.co/images/shiny-solo.png' alt='shiny logo' height=30 />

This wiki adopted from [Web Apps in R: Building your First Web Application in R](https://www.youtube.com/playlist?list=PLtqF5YXg7GLkxx_GGXDI_EiAvkhY9olbe) series.

## What is Shiny

Shiny is an R package that enables users to develop interactive web applications directly within R. It is designed to facilitate the creation of web applications by those already familiar with R, without the need for extensive web development experience. Shiny applications have many uses, from displaying simple data visualisations to hosting more complex analytical tools. To enhance the functionality and appearance of Shiny applications, several extension packages are available, such as Shiny themes for customising the look and Shiny dashboards for creating dashboards. Once developed, Shiny applications can be deployed on a personal server or hosted on the web via platforms like shinyapps.io, allowing for easy access and sharing.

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

```{r}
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

```{r}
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

```{r}
# Run the application by combining the UI and server components
shinyApp(ui = ui, server = server)
```

Once the application runs, it will open in your default web browser or within an RStudio pane (if using RStudio). You can interact with the application by entering a given name and surname, which will be concatenated and displayed in the output area on the web page.