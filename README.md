# 🎮 Global Video Game Sales Analytics | Power BI

An interactive **Power BI dashboard** designed to analyze global video game sales and explore performance across different genres, gaming platforms, publishers, regions, and release years.

## 📊 Project Overview

This project focuses on analyzing video game sales data to understand market performance, regional sales distribution, genre popularity, console performance, and publisher contributions.

The dashboard provides an interactive view of the video game market through KPI cards, visualizations, and slicers.

## 🖥️ Dashboard Preview

<img width="1377" height="867" alt="Dashboard" src="https://github.com/user-attachments/assets/0a85bad8-0429-48b7-995c-4bbb8e885528" />


## 🎯 Project Objectives

- Analyze overall global video game sales.
- Explore sales performance across different genres.
- Compare sales across gaming consoles.
- Understand regional sales distribution.
- Examine sales trends by release year.
- Identify the top publishers based on global sales.
- Explore the relationship between critic scores and global sales.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and columns |
| CSV Dataset | Data source |

## 📁 Dataset Information

**Dataset:** `vgchartz-2024.csv`

The dataset contains approximately 64,016 records and 14 original columns.

Important fields include:

- Game Title
- Console
- Genre
- Publisher
- Developer
- Critic Score
- Total Sales
- North American Sales
- Japanese Sales
- PAL Sales
- Other Regional Sales
- Release Date

## 🧹 Data Cleaning & Preparation

The following data preparation steps were performed:

- Removed unnecessary columns such as image and last update fields.
- Cleaned text fields and standardized column data types.
- Converted numerical fields into appropriate numeric formats.
- Converted release dates into date format.
- Created a Release Year column.
- Replaced missing developer names with "Unknown".
- Retained missing sales and critic score values rather than treating them as zero.
- Created a genre category to group lower-sales genres into "Others".

## 📌 Key Performance Indicators

The dashboard includes four major KPI cards:

1. **Total Global Sales** – Overall reported global sales.
2. **Games with Reported Sales** – Number of games with available sales information.
3. **Total Publishers** – Number of distinct known publishers.
4. **Average Critic Score** – Average available critic score.

## 📈 Dashboard Visualizations

| Visualization | Purpose |
|---|---|
| Sales by Genre | Compares sales performance across genres |
| Regional Sales Distribution | Shows sales contribution across regions |
| Critic Score vs Global Sales | Explores the relationship between critic scores and sales |
| Global Sales by Release Year | Shows sales trends over time |
| Sales by Console | Compares console-wise sales |
| Top 10 Publishers by Global Sales | Highlights leading publishers by sales |

## 🎛️ Interactive Features

The dashboard includes slicers for:

- Release Year
- Console
- Genre
- Publisher

These filters allow users to explore the data dynamically.

## 🧮 DAX Measures

Examples of the measures used in the project:

**Total Sales**
```dax
Total Sales =
SUM('vgchartz-2024'[total_sales])
```

**Total Games**
```dax
Total Games =
COUNTROWS('vgchartz-2024')
```

**Games with Sales**
```dax
Games with Sales =
CALCULATE(
    COUNTROWS('vgchartz-2024'),
    NOT(ISBLANK('vgchartz-2024'[total_sales]))
)
```

**Average Critic Score**
```dax
Average Critic Score =
AVERAGE('vgchartz-2024'[critic_score])
```

**Total Publishers**
```dax
Total Publishers =
CALCULATE(
    DISTINCTCOUNT('vgchartz-2024'[publisher]),
    'vgchartz-2024'[publisher] <> "Unknown"
)
```

**Total Consoles**
```dax
Total Consoles =
DISTINCTCOUNT('vgchartz-2024'[console])
```

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and transformation using Power Query.
- Creating calculated measures and columns using DAX.
- Designing interactive Power BI dashboards.
- Selecting appropriate visualizations for analytical questions.
- Working with missing and incomplete data.
- Presenting data through visual storytelling.

## ⚠️ Data Considerations

- Not every game has reported sales figures.
- Critic scores are unavailable for many records.
- Missing values are not automatically interpreted as zero.
- Analysis is based on the information available in the dataset.

## 📂 Project Files

```text
Global-Video-Game-Sales-Analytics/
│
├── Video_Game_Sales_Dashboard.pbix
├── dashboard-preview.png
├── README.md
└── dataset-source.txt
```

## 🚀 Future Improvements

- Add more detailed regional analysis.
- Explore publisher and genre performance over different periods.
- Add more advanced analytical measures.
- Improve dashboard storytelling and navigation.

## 👨‍💻 Author

**Ajay Vinod N.K.**

Aspiring Data Analyst | BCA Graduate | Power BI | Excel | Python

https://www.linkedin.com/in/ajay-vinod/

https://github.com/ajayvinod123

---

⭐ If you find this project interesting, feel free to explore the repository!
