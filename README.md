# 📊 Decoding Customer Value

## 📖 Overview
This repository contains an analytics project focused on customer data and customer value. It includes a cleaned and feature-engineered dataset folder, a Jupyter notebook named `02_DataVSQL_Queries.ipynb`, a zipped Power BI dashboard file, and a promotion-sunset / ideal-customer-profile document.

The exact SQL engine and the full contents of the dashboard and Word document were not available for inspection in the repository preview. This README therefore describes the visible project files without guessing the database platform or dashboard figures.

## 💡 Motivation
Customer data can help a business understand who its customers are, how they purchase, and which customer groups may be more valuable. This project brings data preparation, query-based analysis, and reporting materials together in one place.

## ✨ Features
- Includes a folder for cleaned and feature-engineered data.
- Includes a notebook for data and SQL-oriented query work.
- Includes a Power BI dashboard package (`.pbix.zip`).
- Includes a promotion sunset plan and ideal customer profile document.
- Works as an analytics and business-reporting project rather than a deployed web application.

## 🧰 Tech Stack
- **Notebook environment:** Jupyter Notebook
- **Data analysis:** Python; the notebook is organized as a data-analysis workflow
- **Query work:** SQL-related work is indicated by the notebook name. The exact SQL engine and dialect need to be confirmed from the notebook cells.
- **Dashboard:** Microsoft Power BI
- **Report:** Microsoft Word (`.docx`)

## 🏗 Architecture
```mermaid
flowchart TD
    A[Source customer data] --> B[Cleaned and feature-engineered data]
    B --> C[Notebook and query analysis]
    C --> D[Customer value findings]
    D --> E[Power BI dashboard]
    D --> F[Promotion sunset plan]
    D --> G[Ideal customer profile]
```

## 🔬 Methodology
The visible repository structure suggests this workflow:
1. Prepare the customer dataset in the cleaned and feature-engineered data folder.
2. Explore the prepared data in the Jupyter notebook.
3. Run the analysis and query steps recorded in the notebook.
4. Present selected findings in the Power BI dashboard.
5. Use the analysis to support the promotion sunset plan and ideal customer profile document.

Check the notebook cells for the exact query engine, calculations, filters, and definitions before reusing the analysis.

## 📦 Installation
For the notebook environment, install Python and Jupyter:

```bash
python -m pip install notebook pandas
```

You will also need:
- The files in `01_CleanedDataset_FeatureEngineered/`.
- Microsoft Power BI Desktop to open the extracted `.pbix` file.
- Microsoft Word or a compatible editor to read the `.docx` report.
- Any database or SQL environment required by the notebook, once confirmed from its connection and query cells.

## ▶️ Execution
1. Clone or download this repository.
2. Open `02_DataVSQL_Queries.ipynb` in Jupyter Notebook.
3. Check and update the notebook's data paths and any database connection settings.
4. Run the notebook cells in order.
5. Extract `03_DASHBOARD_CUSTOMER_VALUE_TASK.pbix.zip` and open the `.pbix` file in Power BI Desktop.
6. Open `04_PromoSunsetPlan_IdealCustomerProfile.docx` to read the written recommendations.

## 📊 Results
The repository includes dashboard and strategy-document deliverables. Their detailed charts, values, and recommendations were not readable from the repository preview used for this review, so this README does not state any customer counts, revenue figures, or business outcomes. Add a short summary of the actual dashboard findings here after checking the files.

## 🔮 Future Improvements
- Add a data dictionary with definitions for every important field.
- Document the SQL platform, database schema, and query steps.
- Add a clear notebook setup section and sample data paths.
- Add a short summary of the main dashboard findings and key metrics.
- Explain how customer value and promotion decisions are calculated.
- Add data privacy notes and remove any personal or sensitive customer information from shared samples.
