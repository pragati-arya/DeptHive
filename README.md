
# DEPTHIVE
### AI-Powered Organizational Intelligence & Decision Support Platform

DEPTHIVE is an organizational intelligence platform designed to help institutions transform raw data into meaningful insights. It provides a centralized workspace to upload, process and analyse organizational data, monitor performance, identify potential risks and support data-driven decision-making.

## Overview

Organizations often maintain information across multiple spreadsheets and files, making it difficult to understand overall performance and identify areas that need attention.

DEPTHIVE addresses this challenge by bringing data analysis, performance monitoring, risk identification and decision support together in one platform.

## Features

- **Role-Based Access:** Separate dashboards for College Administrators and Heads of Departments.
- **Data Upload:** Upload academic datasets using CSV and Excel files.
- **Data Validation:** Check missing values, duplicate records and data quality.
- **Academic Performance Analysis:** Monitor student performance and academic indicators.
- **Student Risk Review:** Identify students who may require additional attention.
- **Department Intelligence:** Analyse department-level performance and records.
- **Data Visualization:** Present insights through interactive charts and dashboards.
- **Placement & Internship Intelligence:** Organize and analyse placement-related information.
- **DEPTHIVE Copilot:** An interface for accessing analytical assistance.

## Technology Stack

| Technology | Usage |
|---|---|
| Python | Backend programming |
| Streamlit | Web application |
| Pandas | Data processing |
| NumPy | Numerical computation |
| Scikit-learn | Machine learning |
| Plotly | Data visualization |
| SQLite | Database management |

## System Workflow

1. Upload CSV or Excel datasets.
2. Validate and inspect the uploaded data.
3. Clean and prepare the dataset.
4. Perform exploratory data analysis.
5. Analyse academic and organizational performance.
6. Identify potential risks and unusual patterns.
7. Display insights through interactive dashboards.
8. Support informed decision-making.

## Machine Learning Techniques

DEPTHIVE's analytical framework incorporates:

- **Random Forest:** For suitable classification and prediction tasks.
- **Isolation Forest:** For identifying unusual observations and potential anomalies.

The use of these techniques depends on the selected analytical task and the availability of suitable data.

## User Roles

**College Administrator**
- Institutional overview
- Department-level performance
- Organizational data management
- Performance and risk analysis

**Head of Department**
- Department-specific academic overview
- Academic roster uploads
- Student performance monitoring
- Student risk review
- Department intelligence

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/pragati-arya/DEPTHIVE.git
```

**2. Navigate to the project folder**

```bash
cd DEPTHIVE
```

**3. Create a virtual environment**

```bash
python -m venv .venv
```

**4. Activate the environment (Windows)**

```bash
.venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Run the application**

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

## Future Scope

- Advanced predictive analytics
- Explainable AI-based insights
- Improved root cause analysis
- Intelligent recommendations
- What-if analysis and simulation
- Decision outcome tracking
- Integration with additional organizational data sources

## Limitations

DEPTHIVE is currently a prototype. Its analytical outputs depend on the quality and availability of uploaded data. Risk indicators and predictions should be reviewed by authorized users before making organizational decisions.

## Project Details

**Project:** DEPTHIVE  
**Category:** Artificial Intelligence | Data Analytics | Decision Support System  
**Developer:** Pragati Arya  
**GitHub:** [pragati-arya](https://github.com/pragati-arya)

---

*DEPTHIVE – Turning Organizational Data into Meaningful Intelligence.*
