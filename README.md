#  Netflix Content Analysis — Power BI Dashboard

An exploratory data analysis and interactive visualization project built in **Microsoft Power BI Desktop** using the `netflix_titles.csv` dataset. This dashboard uncovers trends in Netflix's catalog growth, content ratings, global distribution, and genre popularity across titles released between **1925 and 2021**.

##  Dashboard Preview

![Netflix Power BI Dashboard](netflix_dashboard.png)

---

##  Key Dashboard KPIs

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Shows** | **8,800** | Cleaned catalog records after removing 7 malformed/null-rating entries |
| **Total Ratings** | **18** | Distinct maturity classifications across the catalog |
| **Genre Shows** | **515** | Unique `listed_in` genre combinations |
| **Total Directors** | **4.527K** | Distinct director entries across movies and series |
| **Release Year Span** | **1925 – 2021** | Earliest to most recent title release year |

---

##  Data Loading & Transformation (Power Query ETL)

Before building visuals and DAX measures, `netflix_titles.csv` (**8,807 raw rows**, **12 columns**: `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, and `description`) was loaded into **Power Query Editor** in Power BI Desktop and transformed through the following steps:

1. **Data Ingestion & Header Promotion**
   * Connected to `netflix_titles.csv` via **Get Data → Text/CSV** with UTF-8 encoding.
   * Applied **Use First Row as Headers** so all 12 source fields mapped properly.
2. **Whitespace Cleanup & Date Parsing**
   * Applied **Transform → Format → Trim** across text columns (`date_added`, `title`, `country`, `listed_in`) to remove leading and trailing spaces (88 rows in `date_added` contained leading whitespace).
   * Converted `date_added` from **Text** to **Date** data type, enabling Power BI's built-in Date Hierarchy (`Year`, `Quarter`, `Month`, `Day`).
   * Enforced **Whole Number** typing on `release_year` and **Text** typing on categorical columns.
3. **Data Cleaning & Filtering Malformed Rows (`8,807 → 8,800` Records)**
   * Identified 3 records (`s5542`, `s5795`, `s5814`) where runtime values (`74 min`, `84 min`, `66 min`) had shifted into the `rating` column, leaving `duration` empty.
   * Identified 4 records (`s5990`, `s6828`, `s7313`, `s7538`) with missing (`null`) `rating` entries.
   * Filtered out these 7 incomplete/shifted rows in Power Query, resulting in a clean analytical table of **8,800 titles**.
4. **Handling Missing Categorical Values**
   * Standardized missing metadata across descriptive columns (`director`: 2,634 nulls; `country`: 831 nulls; `cast`: 825 nulls) using **Replace Values** (`null` → `"Unknown"`) so geographic visuals, slicers, and distinct counts render cleanly without blank bias.
5. **Feature Engineering (`Duration in mins`)**
   * Created a numeric **`Duration in mins`** column from the mixed-text `duration` field (e.g., `"90 min"`, `"2 Seasons"`) using **Extract → Text Before Delimiter** (`" "`) and converted the output to **Whole Number** for numeric aggregation.
6. **Model Load (`Close & Apply`)**
   * Verified column quality and distribution profiles in Power Query, then clicked **Close & Apply** to load the transformed `netflix_titles` table into the Power BI data model.

---

##  Dataset Analysis & Key Insights

### 1. Content Type Split (Movies vs. TV Shows)
* **Movies:** **6,131 titles (~69.62%)** — Feature films dominate the overall catalog, averaging **99.6 minutes** in runtime (median: 98 mins).
* **TV Shows:** **2,676 titles (~30.38%)** — Multi-season and limited series represent nearly a third of the library, with **67.0%** (1,793 shows) running for a single season.

### 2. Catalog Growth Over Time (1925 – 2021)
* **Historical Baseline:** Content released prior to 2000 makes up a small fraction of the catalog, with the earliest title dating back to **1925**.
* **Exponential Expansion (2015 – 2020):** Catalog additions accelerated sharply after 2015, peaking in **2017–2018** for Movie releases, **2020** for TV Show releases, and **2019** (2,016 titles) and **2020** (1,879 titles) by date added to Netflix.

### 3. Audience Ratings Breakdown
* **Mature & Teen Focus:** **TV-MA** (3,207 titles) and **TV-14** (2,160 titles) are by far the largest rating categories, accounting for over **60%** of all content.
* **Family & General Audiences:** **TV-PG** (863), **R** (799), and **PG-13** (490) round out the top five ratings across the **18** distinct rating labels.

### 4. Top Genres & Categories
* **515 unique genre combinations** are tracked across the catalog.
* **International Movies** (2,752), **Dramas** (2,427), **Comedies** (1,674), **International TV Shows** (1,351), **Documentaries**, and **Stand-Up Comedy** lead overall catalog volume.

### 5. Geographic Distribution & Creators
* **Global Reach:** Content spans over **120+ countries**, led by the **United States** (2,818 single-country titles; 3,689 including co-productions), **India** (972 single-country; 1,046 total), and the **United Kingdom** (419 single-country; 804 total).
* **Directors:** Over **4,527 unique directors** are represented across the dataset.

---

##  Repository Structure

```text
├── Netflix Dashboard.pbix    # Interactive Power BI Desktop report & Power Query steps
├── netflix_titles.csv        # Raw source dataset (8,807 records)
├── netflix_dashboard.png     # High-resolution dashboard snapshot
├── index.html                # GitHub Pages portfolio showcase page
└── README.md                 # Project documentation, ETL steps, and dataset insights
```

---

##  Tools & Techniques Used

* **Power BI Desktop:** Data modeling, visual design, custom dark-theme branding, DAX measures, and interactive cross-filtering.
* **Power Query (M):** Data type formatting (`date_added`, `release_year`), whitespace trimming, row filtering, null replacement, and duration parsing (`Duration in mins`).
* **Visualizations Built:** KPI Cards, Horizontal Bar Charts, Donut Chart, Map Visual, and Stacked Area Trend Chart.

---

##  How to View or Run Locally

1. **View Online (GitHub Pages):** Visit the live [GitHub Pages Showcase](https://<your-username>.github.io/netflix-powerbi-dashboard/) *(replace `<your-username>` with your GitHub username after enabling Pages in **Settings → Pages**)*.
2. **Explore in Power BI:** Download `Netflix Dashboard.pbix` and open it with [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. **Inspect ETL Steps:** In Power BI Desktop, navigate to **Home → Transform data** to review every Applied Step inside Power Query Editor.
