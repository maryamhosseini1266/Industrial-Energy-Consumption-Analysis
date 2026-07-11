# Industrial Energy Consumption Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow)](https://powerbi.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](https://opensource.org/licenses/MIT)

## 📖 Overview

This project presents a comprehensive **energy consumption analysis** for industrial manufacturing plants. By analyzing electricity bill data and 15-minute interval demand readings, this project identifies usage patterns, peak demand hours, and actionable opportunities for energy optimization and cost reduction.

The analysis helps industrial facilities:
- Understand their **electricity consumption behavior**
- Identify **peak demand hours** and **base load** (Base Demand)
- Detect **sudden changes** and **anomalies** in consumption
- Propose **cost-saving strategies** and evaluate potential for **Energy Saving Certificates**

---

## 🛠 Tools & Technologies

| Category | Tools |
| :--- | :--- |
| **Programming** | Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn) |
| **Visualization** | Power BI, Matplotlib |
| **Data Processing** | Excel, CSV, PDF parsing |
| **Version Control** | Git & GitHub |

---

## 📊 Key Insights Extracted

### 1. Peak Consumption Hours
- **Peak hours:** 10:00 AM to 1:00 PM  
- **Average demand during peak:** ~1,563 kW  
- These hours account for **37% of total daily consumption**.

### 2. Daily Production Stop Pattern
- A **regular production stop** occurs between **4:00 AM and 5:30 AM**.
- This pattern was observed in **over 99% of the days** analyzed.
- **Reduction during this period:** ~400 kW.

### 3. Weekly Consumption Patterns
- **Highest consumption days:** Monday to Wednesday (~1,268 kW average).
- **Lowest consumption day:** Friday (~1,047 kW, ~20% lower than peak days).

### 4. Base Demand
- The **Base Demand** (minimum consumption even when idle) is calculated as **770 kW**.

### 5. Sudden Changes (Anomalies)
- Most sudden changes occur at:
  - **6:00 AM** (291 instances)
  - **7:00 AM** (240 instances)
- These indicate the start of shifts and equipment startup.

### 6. End of Working Hours
- The main production activity typically ends at **8:00 PM**.
- After 8:00 PM, consumption gradually drops to the Base Demand level.

---

## 📂 Project Structure

```
Industrial-Energy-Consumption-Analysis/
│
├── data/
│   └── sample_demand_data.csv          # Sample 15-min interval demand data
│
├── notebooks/
│   └── energy_analysis.ipynb           # Main Jupyter Notebook with full analysis
│
├── reports/
│   └── energy_optimization_report.pdf  # Final report (with anonymized company names)
│
├── dashboard/
│   └── energy_dashboard.pbix           # Power BI dashboard file
│
├── README.md                           # Project documentation
└── requirements.txt                    # Python dependencies
```

---

## 🚀 How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/Industrial-Energy-Consumption-Analysis.git
cd Industrial-Energy-Consumption-Analysis
```

### 2. Install Python Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Jupyter Notebook
```bash
jupyter notebook notebooks/energy_analysis.ipynb
```

### 4. Open the Power BI Dashboard (Optional)
- Open the `.pbix` file in Power BI Desktop to interact with the dashboard.

---

## 📈 Sample Visualizations

*(You can insert screenshots of your key charts here)*

> **Example:** Average consumption by hour – showing the peak hours (10 AM – 1 PM).
> 
> **Example:** Daily demand pattern – highlighting the production stop at 4–5:30 AM.

---

## 🔮 Future Improvements

- Add **forecasting models** (ARIMA, Prophet) to predict future consumption.
- Integrate **external data** (temperature, holidays) for better pattern detection.
- Develop a **real-time monitoring dashboard**.
- Apply **machine learning clustering** for customer segmentation.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!  
Feel free to check the [issues page](https://github.com/your-username/Industrial-Energy-Consumption-Analysis/issues).

---

## 📝 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

## 👩‍💻 Author

**Maryam Hosseini**  
- [LinkedIn](https://www.linkedin.com/in/your-profile)  
- [GitHub](https://github.com/your-username)

---

## 🙏 Acknowledgements

- Special thanks to the **Nik Andishan Energy Maham Shargh** company for providing the opportunity to work on this real-world project.
- Inspired by real-world energy optimization challenges in the industrial sector.

---

*"Turning raw data into actionable energy insights."* 🌱⚡