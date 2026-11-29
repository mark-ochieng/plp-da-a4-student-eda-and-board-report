# PLP Data Analytics – Assignment 4
## Student EDA and Duka Electronics Board Report

**Repository:** `plp-da-a4-student-eda-and-board-report`

## Project Overview

This assignment demonstrates two important aspects of data analytics: Exploratory Data Analysis (EDA) and communicating business insights through visual reports and interactive dashboards.

### Engagement 1: County Education Office – Student Performance EDA

Analysed a synthetic dataset of 1,200 students generated using seed 55 to identify performance patterns, learners at risk and factors associated with academic performance.

**Notebook:** `student_eda.ipynb`

**Key EDA Insights**

1. **Student performance:** 99 students (8.25%) were classified as At Risk, 672 (56%) as Meeting expectations and 429 (35.75%) as Exceeding expectations.
2. **Study hours:** Study hours had a positive correlation of 0.704 with average scores. The fitted trend line had a slope of 2.117 and an R² of 0.495.
3. **School-type gap:** Private schools recorded an average score of 76.01 compared with 70.46 in public schools, a difference of 5.55 points.
4. **County differences:** Nairobi had the highest share of At Risk learners at 9.24%, followed by Mombasa at 8.96%.
5. **Attendance and performance:** Average scores increased across attendance bands for both school types. The private-school advantage persisted across attendance bands and study-hour quartiles.

**Recommendations**

- Prioritise learner-support interventions in Nairobi and other counties with relatively high At Risk shares.
- Strengthen attendance monitoring and structured study support, particularly for learners with lower attendance and study hours.

### Engagement 2: Duka Electronics – H1 2026 Board Report

Analysed 1,000 sales transactions from January to June 2026 to identify revenue patterns across branches, products, channels and months.

**Notebook:** `board_report.ipynb`

**Key Results**
- Total revenue: KES 71,792,500
- Total orders: 1,000
- Average order value: KES 71,792.50
- Top branch: Nairobi
- Top product: Laptop
- Top sales channel: In-store

### One-Page Board Report

![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)

[View the interactive Looker Studio dashboard](https://datastudio.google.com/reporting/92da6fb8-148b-48b8-a0e6-08393483b01a)

Dashboard documentation and screenshots: `dashboard.md`

## How to Run the Projects

### Requirements

Python 3 and the libraries listed in `requirements.txt` are required.

Install dependencies:

```bash
pip install -r requirements.txt
```

### Generate the datasets

Run:

```bash
python generate_data.py
```

This generates the student-performance and Duka Electronics datasets using their specified random seeds.

### Run the notebooks

Open the notebooks using Jupyter Notebook, JupyterLab or Google Colab:

1. `student_eda.ipynb` – Student performance exploration and analysis.
2. `board_report.ipynb` – Duka Electronics analysis, chart design and board report.

Run each notebook from top to bottom after generating the datasets.

## Repository Structure

```text
plp-da-a4-student-eda-and-board-report/
│
├── README.md
├── generate_data.py
├── student_eda.ipynb
├── board_report.ipynb
├── dashboard.md
├── requirements.txt
│
├── figures/
│   ├── student_score_histogram.png
│   ├── study_hours_boxplot.png
│   ├── performance_band_bar.png
│   ├── before.png
│   ├── after.png
│   ├── dashboard_overview.jpeg
│   └── dashboard_breakdowns.jpeg
│
└── reports/
    └── duka_board_report.png
```

## Board Summary (150 Words)

Duka Electronics generated KES 71,792,500 from 1,000 orders in the first half of 2026, with an average order value of KES 71,792.50. Nairobi was the strongest branch, contributing KES 26,106,100, or 36.4% of revenue. In-store sales generated KES 40,969,200 (57.1%), while online sales contributed KES 22,786,100 (31.7%). Laptops were the leading product at KES 41,535,000 (57.9%), followed by tablets at KES 19,348,000 (26.9%). Revenue peaked in April at KES 13,518,300 before falling to KES 10,903,400 in June. For the second half, protect laptop availability while testing ways to grow tablet and other product sales. Strengthen online sales through targeted campaigns and a smoother customer journey. Review performance in lower-revenue branches to identify local demand, stock and service gaps. Track monthly results by branch, channel and product so management can evaluate these actions and adjust investment based on evidence. The dashboard enables leaders to monitor these measures using interactive filters consistently.
