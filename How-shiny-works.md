### How shiny recognize ui.R, server.R, app.R?

### ui.R, server.R

Prior to **Shiny 0.10**, the `server.R` and `ui.R` files required calls to `shinyServer()` and `shinyUI()` respectively.

### app.R

As of **Shiny 0.10.2**, applications can be created with a single file, `app.R`, which contains both the UI and server code. This file must return an object created by the `shinyApp()` function.

```R
## app.R ##
server <- function(input, output) {
  output$distPlot <- renderPlot({
    hist(rnorm(input$obs), col = 'darkgray', border = 'white')
  })
}

ui <- fluidPage(
  sidebarLayout(
    sidebarPanel(
      sliderInput("obs", "Number of observations:", min = 10, max = 500, value = 100)
    ),
    mainPanel(plotOutput("distPlot"))
  )
)

shinyApp(ui = ui, server = server)
```

This method is more appropriate for smaller applications; for larger applications, you may find that having separate `ui.R` and `server.R` files makes your code easier to manage.

### Reference:
1. [App formats and launching apps](https://shiny.rstudio.com/articles/app-formats.html)