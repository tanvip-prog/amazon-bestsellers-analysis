# Amazon Top 50 Bestselling Books Analysis (2009–2019)

An exploratory data analysis (EDA) of Amazon's annual Top 50 Bestselling Books dataset (550 entries, 2009–2019) using Python, Pandas, and Matplotlib.

## Data Cleaning & Quality Checks
- Verified **0 missing values** and **0 exact duplicate rows**.
- Identified and standardized **2 inconsistent author spellings** that differed by spacing/punctuation: `J. K. Rowling` → `J.K. Rowling` and `George R. R. Martin` → `George R.R. Martin`.
- Investigated **12 free (`$0`) entries** (e.g., *To Kill a Mockingbird*, *Diary of a Wimpy Kid* titles, and *The Constitution of the United States*) and noted minor title truncations in the raw CSV.

## Key Findings
- **Non-Fiction leads in volume, Fiction leads in engagement:** Non-Fiction accounted for **310 appearances** (191 unique titles) vs. **240** for Fiction (160 unique titles), averaging **$14.84** per book compared to **$10.85** for Fiction. However, Fiction averaged higher ratings (**4.65** vs. **4.60**) and significantly more reviews (**15,684** vs. **9,065**).
- **Consistent hit-makers vs. repeat classics:** Jeff Kinney led with **12 appearances across 12 unique titles**, followed by Rick Riordan (**11 appearances, 10 unique**). By contrast, institutional authors like the American Psychological Association (10 appearances) and Gallup (9 appearances) ranked high solely through single reference books repeating each year.
- **Year-over-year dominance:** Non-Fiction outnumbered Fiction on the Top 50 list in **10 out of 11 years**—2014 was the only year Fiction took the majority (**29 vs. 21**).

## Visualizations

### Top 10 Bestselling Authors
![Top 10 Authors](top_authors.png)

### Genre Share Over Time (2009–2019)
![Genre by Year](gen_dist.png)

### Price vs. User Rating by Genre
![Price vs Rating](rating.png)

### Average Price & Rating by Genre
![Genre Comparison](avg-rating-price.png)

## Tech Stack & How to Run
- **Tools:** Python, Pandas, Matplotlib, Jupyter Notebook

```bash
git clone <your-repo-url>
cd amazon-bestsellers-analysis
pip install -r requirements.txt
# Open analysis.ipynb in VS Code or Jupyter and run all cells
