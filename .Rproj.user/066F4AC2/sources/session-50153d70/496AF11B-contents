# Load libraries
library(shiny)
library(leaflet)
library(plotly)
library(dplyr)
library(ggplot2)
library(sf)
library(shinythemes)
library(DT)
library(rsconnect)


# --- 1. UI (User Interface) ---
ui <- fluidPage(
  theme = shinytheme("flatly"),
  titlePanel("Mombasa Health & Nutritional Diversity (MDD) Tracker"),
  
  sidebarLayout(
    sidebarPanel(
      width = 3,
      h4("Filters"),
      selectInput("Sub_County", "Select Sub County:", 
                  choices = c("All", "Changamwe", "Kisauni", "Likoni", "Mvita")),
      
      sliderInput("mdd_range", "MDD Score Filter:",
                  min = 0, max = 100, value = c(0, 100)),
      
      hr(),
      downloadButton("downloadData", "Export CSV")
    ),
    
    mainPanel(
      width = 9,
      # High-level Summary Row (Spaced out)
      fluidRow(
        column(4, wellPanel(h4("Total Facilities"), h3(textOutput("total_count")))),
        column(4, wellPanel(h4("Avg MDD Score"), h3(textOutput("avg_mdd")))),
        column(4, wellPanel(h4("Data Quality"), h3("Verified", style = "color: green;")))
      ),
      
      tabsetPanel(
        # Tab 1: Map with Clustering
        tabPanel("Map View", 
                 leafletOutput("map", height = "600px")),
        
        # Tab 2: Stats (Split into rows to avoid crowding)
        tabPanel("Statistical Trends", 
                 br(),
                 plotlyOutput("boxPlot", height = "300px"),
                 hr(),
                 plotlyOutput("barPlot", height = "500px")),
        
        # Tab 3: Searchable Table (Best for "Crowded" data)
        tabPanel("Data Explorer", 
                 br(),
                 DTOutput("rawTable"))
      )
    )
  )
)

# --- 2. Server Logic ---
server <- function(input, output, session) {
  
  # 1. Load the data
  raw_df <- reactive({
    # Use a unique name like 'm_data' instead of 'df'
    m_data <- read.csv("mombasa_mdd_score.csv")
    return(m_data)
  })
  
  # 2. Automatically update the dropdown choices
  observe({
    df_temp <- raw_df()
    unique_subcounties <- sort(unique(df_temp$Sub_County))
    
    updateSelectInput(session, "Sub_County",
                      choices = c("All", unique_subcounties))
  })
  
  # 3. Reactive filtering - THE CRITICAL FIX IS HERE
  filtered_data <- reactive({
    # We call the reactive function raw_df() to get the data
    data_to_filter <- raw_df() %>%
      filter(Minimum_Dietary_Diversity_Score >= input$mdd_range[1],
             Minimum_Dietary_Diversity_Score <= input$mdd_range[2])
    
    if (input$Sub_County != "All") {
      data_to_filter <- data_to_filter %>% filter(Sub_County == input$Sub_County)
    }
    return(data_to_filter)
  })
  
  # --- All other outputs stay exactly as you had them, using filtered_data() ---
  output$total_count <- renderText({ nrow(filtered_data()) })
  output$avg_mdd <- renderText({ round(mean(filtered_data()$Minimum_Dietary_Diversity_Score, na.rm = TRUE), 1) })
  
  output$map <- renderLeaflet({
    req(nrow(filtered_data()) > 0)
    leaflet(filtered_data()) %>%
      addProviderTiles(providers$CartoDB.Positron) %>%
      addCircleMarkers(
        ~Longitude, ~Latitude, 
        clusterOptions = markerClusterOptions(), 
        color = "#e74c3c", radius = 6, fillOpacity = 0.8,
        popup = ~paste0("<b>Facility:</b> ", Facility_N, "<br><b>MDD:</b> ", Minimum_Dietary_Diversity_Score)
      )
  })
  
  output$boxPlot <- renderPlotly({
    p <- ggplot(filtered_data(), aes(x = Sub_County, y = Minimum_Dietary_Diversity_Score, fill = Sub_County)) +
      geom_boxplot(alpha = 0.7) +
      theme_minimal() +
      labs(title = "MDD Spread by Sub-County", x = "", y = "Score")
    ggplotly(p)
  })
  
  output$barPlot <- renderPlotly({
    top_data <- filtered_data() %>%
      slice_max(order_by = Minimum_Dietary_Diversity_Score, n = 15)
    
    p <- ggplot(top_data, aes(x = reorder(Facility_N, Minimum_Dietary_Diversity_Score), 
                              y = Minimum_Dietary_Diversity_Score, fill = Sub_County)) +
      geom_col() +
      coord_flip() +
      theme_minimal() +
      labs(title = "Top 15 Facilities by MDD Score", x = "", y = "Score")
    ggplotly(p)
  })
  
  output$rawTable <- renderDT({
    datatable(filtered_data(), options = list(pageLength = 10, scrollX = TRUE))
  })
  
  output$downloadData <- downloadHandler(
    filename = function() { paste("mombasa-mdd-", Sys.Date(), ".csv", sep="") },
    content = function(file) { write.csv(filtered_data(), file) }
  )
}

shinyApp(ui = ui, server = server)
