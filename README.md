# synent-task2-iris-khushi

**Sem 6 Internship — Task 2: Data Visualization**  
**Author:** Khushi  
**Dataset:** Iris Dataset

---

## Problem Statement

The goal of this task is to **visualize patterns in the Iris dataset** using common exploratory data analysis (EDA) charts. The project loads and explores the data, then creates clear visualizations to compare species and numeric features.

**Objectives:**

- Create a **bar chart**, **histogram**, and **scatter plot**
- **Compare features** across the three Iris species
- Produce **clear and meaningful** visualizations with proper labels and interpretation

---

## Dataset Details

| Property | Description |
|----------|-------------|
| **Name** | Iris Flower Dataset |
| **File** | `Iris.csv` |
| **Rows** | 150 |
| **Columns** | 6 (`Id`, `SepalLengthCm`, `SepalWidthCm`, `PetalLengthCm`, `PetalWidthCm`, `Species`) |
| **Target** | `Species` (3 classes) |
| **Missing values** | None |
| **Class balance** | 50 samples each: Iris-setosa, Iris-versicolor, Iris-virginica |

**Feature summary (approximate):**

| Feature | Mean | Role |
|---------|------|------|
| SepalLengthCm | 5.84 cm | Sepal measurement |
| SepalWidthCm | 3.05 cm | Sepal measurement |
| PetalLengthCm | 3.76 cm | Petal measurement (strong discriminator) |
| PetalWidthCm | 1.20 cm | Petal measurement (strong discriminator) |

---

## Approach

1. **Load & explore** — Read `Iris.csv` with pandas; inspect shape, dtypes, `describe()`, and missing values.
2. **Bar chart** — Count samples per species to confirm class balance.
3. **Histogram** — Plot distribution of `PetalLengthCm` to study spread and skew.
4. **Scatter plot** — Plot `SepalLengthCm` vs `PetalLengthCm`, colored by species.
5. **Feature comparison** — Use pairplot, correlation heatmap, boxplot, and grouped mean bar chart to compare numeric features across species.

**Tools:** Python 3, pandas, NumPy, matplotlib, seaborn  
**Notebook:** `iris.ipynb`

---

## Results

| Visualization | Key finding |
|---------------|-------------|
| **Bar chart** | Balanced dataset — **50 samples per species** |
| **Histogram** | Petal length is right-skewed; lower values align with Setosa |
| **Scatter plot** | **Iris-setosa** separates clearly from versicolor and virginica on sepal vs petal length |
| **Pairplot** | Petal length and petal width best separate the three species |
| **Heatmap** | Strong correlation (~**0.96**) between `PetalLengthCm` and `PetalWidthCm` |
| **Boxplot / mean bar chart** | Distinct median and mean values per species; petal features differ most |

**Conclusion:** Petal measurements are the most useful for distinguishing species; Setosa is linearly separable from the other two classes in 2D scatter views.

---

## Project Structure

```
synent-task2-iris-khushi/
├── Iris.csv          # Dataset
├── iris.ipynb        # Analysis & visualizations
├── requirements.txt  # Python dependencies
└── README.md         # This file
```

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook iris.ipynb
```

Run all cells from top to bottom. Plots render inline in Jupyter or VS Code with the Jupyter extension.

---

## Repository Naming (Synent Format)

```
synent-task<tasknumber>-<projectname>-<yourname>
```

This repository: **`synent-task2-iris-khushi`**

- Task number: `2`
- Project name: `iris`
- Your name: `khushi`

**Note:** Create a **separate public repository** for each internship task.
