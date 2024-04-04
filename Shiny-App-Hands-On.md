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
