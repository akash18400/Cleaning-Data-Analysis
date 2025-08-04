# Cleaning-Data-Analysis
# 🏙️ NYC Airbnb Data Cleaning and Visualization

This project involves cleaning, analyzing, and visualizing Airbnb listing data from New York City (2019). It focuses on ensuring data integrity, handling missing values, removing duplicates and outliers, and generating insights through visualizations.

## 📌 Dataset

- Source: Inside Airbnb (AB_NYC_2019.csv)
- Records: 48,895 rows
- Features include: `name`, `host_name`, `neighbourhood`, `price`, `room_type`, `availability_365`, etc.

## ✅ Key Cleaning Tasks

1. **Missing Data Handling**
   - Replaced missing `name` and `host_name` with `"Unknown"`.
   - Filled missing `reviews_per_month` with `0`.
   - Dropped `last_review` (many nulls, not crucial for analysis).

2. **Duplicate Removal**
   - Removed duplicate rows.

3. **Standardization**
   - Standardized column names to lowercase with underscores.

4. **Outlier Detection**
   - Removed listings with:
     - Price ≤ 0 or ≥ 1000
     - Minimum nights > 365

## 📊 Visualizations

### 1. Top 10 Neighbourhoods by Number of Listings
Highlights the most popular areas for Airbnb listings in NYC.

### 2. Average Price by Borough (Neighbourhood Group)
Shows which boroughs have the highest average prices.

### 3. Price Distribution by Room Type
Boxplot of price ranges for:
- Entire home/apt
- Private room
- Shared room

(Filtered to remove outlier prices above $500.)

## 💡 Real-World Use Cases

- 🧹 **Data Cleaning Best Practices**: Demonstrates how to handle real-world, messy datasets in a structured way.
- 🏘️ **Market Research**: Hosts and investors can identify high-demand areas in NYC.
- 📈 **Business Intelligence**: Pricing trends help hosts optimize their listings.
- 🗺️ **Urban Planning**: City officials can analyze the distribution of short-term rentals.
- 🎓 **Education**: Ideal for students learning EDA, data wrangling, and visualization.

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib

## 📁 Output

- `AB_NYC_2019_cleaned.csv`: Cleaned and ready-to-use dataset
- Visual plots for insights
- (Optional) Map overlays if enabled

## 🚀 Future Enhancements

- Interactive map using `folium` or `plotly`
- Streamlit web app for live exploration
- Time-series analysis on `last_review` (if restored)
- Integration with NYC zoning maps

## 📷 Sample Visualization

![Top Neighbourhoods](images/top_neighbourhoods.png)

## 👨‍💻 Author

**Aakash Jatla**  
*Data Enthusiast | Python Developer | AI Explorer*

## 📜 License

This project is licensed for educational and research purposes.
