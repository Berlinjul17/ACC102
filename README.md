# China Macroeconomic Data Analysis

## 1. Problem & User
This project analyzes China’s macroeconomic trends (GDP, CPI, and exports) from 2000 to 2024. The analysis helps users understand economic growth, inflation dynamics, and trade performance. The target audience includes students, economic analysts, and anyone interested in China’s economy.

## 2. Data
- **Source**: Simulated based on World Bank Open Data standards (for educational use).
- **Access date**: April 22, 2026
- **Key fields**: Year, GDP (USD), CPI (%), Exports (USD), GDP Growth Rate (%), Export-to-GDP Ratio (%)

## 3. Methods
The analysis follows a complete data science workflow:
1. Data initialization: Created a structured dataset with GDP, CPI, and export values.
2. Data cleaning: Checked missing values, calculated GDP growth rate and export-to-GDP ratio.
3. Statistical analysis: Generated descriptive statistics and analyzed indicator correlations.
4. Visualization: Plotted time-series trends and distributions using matplotlib and seaborn.

## 4. Key Findings
- GDP grew from ~1.2 trillion USD (2000) to ~18.3 trillion USD (2024), with average annual growth ~12.33%.
- Average CPI inflation was ~2.03%, indicating stable price levels.
- Export-to-GDP ratio peaked in the mid-2000s, reflecting strong global trade integration.
- GDP growth and CPI showed weak negative correlation (-0.10), suggesting other factors drove growth.

## 5. How to run
1. Open the repository in GitHub.
2. Download or open `economic_analysis.ipynb`.
3. Run all cells in Jupyter Notebook/VS Code (no internet required).
4. View generated charts and analysis results.

## 6. Product link / Demo
- **Notebook**: [GitHub Notebook Link]
- **Demo**: A 1–3 minute screen recording showing the analysis workflow and key results.

## 7. Limitations & Next Steps
### Limitations
- Simulated data (not raw World Bank API data).
- No control variables (e.g., interest rates, government spending) included.
### Next Steps
- Integrate real World Bank API data.
- Add time-series forecasting for GDP/CPI.
- Expand analysis to include unemployment, industrial production, etc.