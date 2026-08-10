# International Students Mental Health Analysis

## 📌 Project Overview

A short SQL data analysis project exploring the mental health of international students and the relationship between **length of stay** and mental-health indicators.

The analysis was performed using **PostgreSQL** on a student survey dataset.

---

## 🎯 Problem Statement

International students may face challenges related to cultural adaptation, social connection, and mental health.

This project investigates whether **length of stay** is associated with differences in:

* Depression
* Social connectedness
* Acculturative stress

---

## ❓ Research Questions

1. How many international students are there for each length of stay?
2. What is the average depression score for each length of stay?
3. What is the average social connectedness score for each length of stay?
4. What is the average acculturative stress score for each length of stay?
5. How do international students compare with domestic students?

---

## 📂 Dataset

The project uses a student survey dataset containing demographic, academic, social, and mental-health information.

**Dataset:**
[📊 students.csv](./students.csv)

### Key Variables

| Variable    | Description                      |
| ----------- | -------------------------------- |
| `inter_dom` | International / domestic student |
| `stay`      | Length of stay                   |
| `todep`     | Depression score (PHQ-9)         |
| `tosc`      | Social connectedness score       |
| `toas`      | Acculturative stress score       |
| `academic`  | Academic level                   |
| `age`       | Student age                      |
| `gender`    | Gender                           |

---

## 💻 SQL Analysis

All SQL queries and analysis are available in the project notebook.

**Notebook:**
[📓 View SQL Analysis Notebook](./notebook.ipynb)

The main query uses:

* `SELECT`
* `WHERE`
* `GROUP BY`
* `COUNT()`
* `AVG()`
* `ROUND()`
* `ORDER BY`

### Main Analysis Query

```sql
SELECT 
    stay,
    COUNT(inter_dom) AS count_int,
    ROUND(AVG(todep), 2) AS average_phq,
    ROUND(AVG(tosc), 2) AS average_scs,
    ROUND(AVG(toas), 2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC;
```

---

## 🔎 Key Findings

* Most international students in the dataset had stayed for **1–3 years**.
* Depression scores varied across different lengths of stay rather than following a consistent trend.
* International students had **higher average acculturative stress** than domestic students.
* Social connectedness scores were **similar between international and domestic students**.
* Very small sample sizes for longer stays limit strong conclusions for those groups.

---

## 💡 Recommendations

* Provide stronger **mental-health and adjustment support** for international students.
* Develop programs focused on **cultural adaptation and reducing acculturative stress**.
* Encourage **social and peer-support activities** to strengthen student connections.
* Collect more data for students with longer stays to support more reliable analysis.

---

## 🛠️ Tools & Technologies

* PostgreSQL
* SQL
* CSV
* Data Analysis

---

---

## 📌 Conclusion

The analysis suggests that international students experience higher acculturative stress, while the relationship between length of stay and mental-health indicators is not straightforward.

Further analysis using additional factors such as **social support, language proficiency, and academic characteristics** could provide deeper insights.

