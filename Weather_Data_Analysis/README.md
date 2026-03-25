# 🌦️ Real-Time Weather Analytics Dashboard (Power BI)

This project presents an interactive **Real-Time Weather Analytics Dashboard** developed using **Power BI**.  
It visualizes live weather metrics such as **Temperature, Humidity, Pressure, Precipitation, and Wind Speed**, offering clear insights into climatic conditions across different cities or timeframes.  
The dashboard integrates advanced **DAX measures**, custom visuals, and dynamic cards to help users easily monitor environmental changes and analyze key weather parameters effectively.

---

## 📊 Project Overview

The **Weather Analytics Dashboard** provides detailed insights into real-time weather data.  
Each visual card dynamically updates with current readings fetched from the dataset, giving users a clear overview of various atmospheric parameters.  
It also enables trend analysis, comparisons, and conditional formatting to highlight extreme weather conditions.

**Key Highlights:**
- Real-time weather metrics: Temperature, Humidity, Pressure, Precipitation, and Wind Speed  
- DAX-based measures for unit conversions and readable data formats  
- Interactive cards and visuals for each parameter  
- Custom tooltips and KPIs for better analytics  
- Clear, minimal, and professional dashboard layout  

---

## 🎯 Key Features

- 🌡️ **Temperature Card**: Displays current temperature with °C/°F conversion using DAX  
- 💧 **Humidity Card**: Shows humidity percentage dynamically  
- 🌬️ **Wind Speed Card**: Uses DAX measure to show speed with unit “km/h”  
- 🌧️ **Precipitation Card**: Tracks rainfall in millimeters (mm)  
- ⚖️ **Pressure Card**: Displays atmospheric pressure dynamically with “hPa” unit  
- 📈 **Visual Trend Line**: Monitors changing parameters over time  
- 🔁 **Dynamic Filters** for city, date, and weather type  
- 📊 **Professional Color Scheme** with minimal layout for clean visualization  

---

## 🧮 DAX Measures Used

| Measure                 | Example Formula                                           | Purpose                               |
|-------------------------|-----------------------------------------------------------|---------------------------------------|
| Temperature_Display      | `FORMAT(MAX('Current'[current.temp_c]), "0.0") & " °C"` | Display temperature with °C           |
| Humidity_Display         | `FORMAT(MAX('Current'[current.humidity]), "0") & " %"`  | Display humidity percentage           |
| Pressure_Display         | `FORMAT(MAX('Current'[current.pressure_mb]), "0") & " hPa"` | Show pressure with units            |
| Precipitation_Display    | `FORMAT(MAX('Current'[current.precip_mm]), "0.0") & " mm"` | Rainfall representation             |
| WindSpeed_Display        | `FORMAT(MAX('Current'[current.wind_kph]), "0.0") & " km/h"` | Display wind speed                  |

_All values are converted into readable string formats with measurement units to enhance visual clarity in Power BI cards._

---

## 🧰 Tools & Technologies Used

| Tool / Software          | Purpose                                         |
|--------------------------|------------------------------------------------|
| Power BI Desktop         | Data visualization and interactive dashboard creation |
| DAX (Data Analysis Expressions) | Used for calculated measures and formatting |
| Excel / CSV Dataset      | Source of real-time weather data              |
| Power Query Editor       | Data transformation and cleaning              |
| Conditional Formatting   | Highlighting important weather metrics        |

---

## 🚀 How to Use

1. Download or clone this repository.  
2. Open the `Weather_Analytics.pbix` file in **Power BI Desktop**.  
3. Check dataset path and ensure it connects to your CSV or Excel file.  
4. Click **Refresh** to load updated weather readings.  
5. Explore visuals — hover or filter by **city/date** to view detailed metrics.  

---

## 📈 Dashboard Insights

- Real-time monitoring of weather data across cities  
- Comparison of temperature and humidity trends  
- Detection of pressure fluctuations and wind patterns  
- Analysis of rainfall (precipitation) distribution  
- Easy visualization of extreme weather conditions  

---

## 💡 Learnings and Outcomes

- Created dynamic **DAX-based weather measures** with formatted output  
- Designed interactive **Power BI cards and charts**  
- Improved understanding of **Power Query transformation** and data modeling  
- Enhanced skills in **real-time data analytics** and dashboard presentation  

---

## 📷 Dashboard Previews

🖼️ **Dashboard Design 1**  
![Dashboard](https://github.com/rohitrathod1/Weather_Data_Analysis/blob/main/1.png?raw=true)  

🖼️ **Dashboard Design 2**  
![Dashboard](https://github.com/rohitrathod1/Weather_Data_Analysis/blob/main/2.png?raw=true)  

🖼️ **Dashboard Design 3**  
![Dashboard](https://github.com/rohitrathod1/Weather_Data_Analysis/blob/main/3.png?raw=true)  

---

## 👨‍💻 Author

**Rohit Rathod**  
📧 Email: [rohitrathod6132@gmail.com](mailto:rohitrathod6132@gmail.com)  
🔗 LinkedIn: [https://www.linkedin.com/in/rohit-rathod-163292333/](https://www.linkedin.com/in/rohit-rathod-163292333/)  

---

⭐ If you found this project helpful, don’t forget to **star the repository** and share feedback!
