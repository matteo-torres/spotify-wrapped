# Spotify Wrapped

<p align="center">
  <img src="shinydashboard/www/images/kyle.jpg" alt="Kyle MacLachlan as Lorde" width="350" />
  <br>
  <em>Kyle MacLachlan as Lorde</em> 
</p>

## About

Inspired by the iconic Spotify Wrapped experience, this project explores my 2025 Spotify streaming history through a month-by-month analysis of my listening habits. The dashboard highlights my top artists, favorite songs, and other listening patterns.

- Shiny dashboard
- Mobile-responsive user interface
- Data visualization and communication

## Repository Structure

```bash
spotify-wrapped
├── README.md
├── .gitignore
├── analysis
│   ├── functions
│   ├── raw_data
│   ├── create_fresh_theme_dashboard.R
│   ├── spotify_wrapped.qmd
│   └── spotify_wrapped.html
└── shinydashboard
    ├── data
    ├── text
    ├── www
    ├── global.R
    ├── server.R
    └── ui.R
```

## Data

The Extended Streaming History data was requested directly from my Spotify account. It contains my complete streaming history in chronological order, provided as a collection of JSON files.

How to access and clean the data:
```{r}
# load packages
library(hms)
library(here)
library(readr)
library(tidyr)
library(dplyr)
library(jsonlite)
library(lubridate)
```
```{r}
# read data
raw_data_1 <- fromJSON(file(here("analysis", "raw_data", "Streaming_History_Audio_2025.json")))
raw_data_2 <- fromJSON(file(here("analysis", "raw_data", "Streaming_History_Audio_2025_1.json")))
raw_data_3 <- fromJSON(file(here("analysis", "raw_data", "Streaming_History_Audio_2025_2.json")))
```
```{r}
# source cleaning functions
source(here("analysis", "functions", "clean_raw_data.R"))

# clean data
spotify_data_2025 <- clean_raw_data(raw_data_1, raw_data_2, raw_data_3)
```
The processed data is available for download in the `data` subfolder of the shinydashboard.

## Shiny Dashboard Preview
<img src="shinydashboard/www/images/sliderInput.jpg" alt="sliderInput" width="100%" />

The customized sliderInput, styled to resemble Spotify's interface, allows users to select a month numerically. Adjusting the slider dynamically updates the dashboard to display the corresponding monthly summary.

## References

Spotify. (2025). *Extended streaming history* [Unpublished personal dataset].

## Acknowledgements

This project was made possible by Spotify's personal data export and the R Shiny framework, which enabled the development of an interactive dashboard for exploring and visualizing my listening history.