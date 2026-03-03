# Spotify Global Chart Analysis Dashboard

## Project Overview

This project analyzes streaming data from Spotify's global charts to identify top-performing songs and artists. The dashboard provides insights into streaming trends, artist dominance, and chart longevity.

## Business Questions Answered

- **Which songs are getting the most streams globally?**
- **Which artists dominate the streaming landscape?**
- **How long do songs typically stay on the charts?**
- **What is the relationship between chart rank and streaming success?**

## Data Source

- **Dataset:** Spotify Global Chart 2024
- **Source:** Kaggle
- **Size:** 10,602 songs across multiple chart regions
- **Time Period:** 2024

## Data Columns

| Column | Description |
|--------|-------------|
| Source.Name | Chart source (e.g., Spotify, Apple Music) |
| Rank | Current chart position |
| URI | Unique song identifier |
| Artist_Names | Name(s) of the artist(s) |
| Track_Names | Song title |
| Source | The Record Company or Label |
| Peak_Rank | Highest chart position achieved |
| Previous_Rank | Chart position from previous period |
| Weeks_On_Chart | Number of weeks the song has charted |
| Streams | Total number of streams |

## Tools & Technologies Used

- **Data Preparation:** Microsoft Excel
- Identified and filtered out blank rows in the "Weeks_On_Chart" column
- Applied filters in Tableau to exclude zero-week entries for cleaner visualization
- All visualizations reflect cleaned, relevant data only
- **Visualization:** Tableau Public
- **Data Format:** CSV

## Dashboard Contents

### 📊 Dashboard Pages

**Page 1: Top Performers**
- Top 10 songs by total streams (interactive bar chart)
- Quick view of the most-streamed songs globally
- Sortable and filterable by artist or source

**Page 2: Artist Analysis**
- Top 10 artists by total streams
- Shows which artists have the most streaming success
- Reveals dominant forces in the streaming landscape

**Page 3: Chart Longevity**
- Distribution of weeks on chart (histogram)
- Shows how long songs typically stay relevant
- Identifies hit longevity patterns

## Key Findings

- **Sabrina Carpenter dominates the charts** with over 5.7 billion streams, significantly ahead of other artists on the global chart
- **The top two songs have nearly identical streaming numbers**, with "Birds of a Feather" (1.76 billion streams) and "Espresso" (1.76 billion streams) in an extremely tight race.
- **Most songs have a chart lifespan of 15-20 weeks**, with approximately 1,669 songs peaking at around 16 weeks on the charts before declining in popularity

-## How to Use This Dashboard

1. **View the Dashboard:** Open `spotify_dashboard.png` to see the static visualization
2. **Interactive Version:** Download `Spotify_Dashboard.twbx` and open in Tableau Public or Tableau Desktop
3. **Filter Data:** Click on charts to drill down into specific artists, songs, or sources
4. **Export Data:** Right-click on any visualization to export underlying data

## Skills Demonstrated

✅ Data cleaning and preparation in Excel  
✅ Data visualization best practices in Tableau  
✅ Creating multi-sheet dashboards  
✅ Identifying and communicating key business insights  
✅ Working with real-world streaming data  

## Files Included

```
spotify-project/
├── README.md                          # This file
├── spotify_data.csv                   # Raw dataset
├── Spotify_Dashboard.twbx             # Tableau workbook (interactive)
└── spotify_dashboard.png              # Dashboard screenshot
```

## How to Reproduce

1. Download `spotify_data.csv`
2. Open Tableau Public
3. Connect to the CSV file
4. Create three sheets:
   - Top 10 songs by streams (bar chart)
   - Top 10 artists by streams (bar chart)
   - Weeks on chart distribution (histogram)
5. Combine into a single dashboard
6. Format and style as desired

## Future Enhancements

- Add time-series analysis to show streaming trends over time
- Include audio feature analysis (energy, danceability, etc.)
- Create regional comparison views
- Add year-over-year growth metrics
- Implement predictive modeling for future chart performance

## Author

Erika Carr 
Data Analysis Portfolio Project  
March 2026

## Contact

rikicarr10@gmail.com
www.linkedin.com/in/erika-carr-6460161a


---

*This project was created as part of building a data analysis portfolio to demonstrate skills in data exploration, visualization, and business intelligence.*