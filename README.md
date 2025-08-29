<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
</head>
<body>

<h1>Marketing Analytics & Customer Insights</h1>

<p>
  This project analyzes customer marketing data to uncover business insights through
  data cleaning, feature engineering, exploratory data analysis (EDA), and hypothesis
  testing. It examines the impact of age, education, family structure, and channels
  (store/web/catalog) on spending and campaign acceptance, and surfaces revenue drivers
  across products and segments.
</p>

<hr/>

<h2>Table of Contents</h2>
<ol>
  <li><a href="#installation">Installation</a></li>
  <li><a href="#dataset">Dataset</a></li>
  <li><a href="#analysis">Analysis Workflow</a></li>
  <li><a href="#visualizations">Visualizations</a></li>
  <li><a href="#results">Results & Insights</a></li>
  <li><a href="#conclusion">Conclusion</a></li>
  <li><a href="#usage">Usage</a></li>
</ol>

<hr/>

<h2 id="installation">Installation</h2>
<p>Run locally (Python 3.9+ recommended):</p>
<pre>
# 1) Create & activate a virtual environment
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# 2) Upgrade pip
python -m pip install --upgrade pip

# 3) Install dependencies
pip install -r requirements.txt
</pre>

<p>Key packages (if installing manually):</p>
<pre>
pandas
numpy
scikit-learn
matplotlib
seaborn
scipy
</pre>

<hr/>

<h2 id="dataset">Dataset</h2>
<p>
  The dataset contains customer demographics, education, marital status, household
  composition, channel transactions (web/catalog/store), product spend, and campaign
  outcomes. A cleaned version (<code>marketing_data_cleaned.csv</code>) is produced after:
</p>
<ul>
  <li>Standardizing categories (e.g., Education, Marital_Status)</li>
  <li>Cleaning <code>Income</code> (removing <code>$</code> and commas, coercing to numeric)</li>
  <li>Imputing missing <code>Income</code> by education × marital status mean</li>
  <li>Engineering: <code>TotalChildren</code>, <code>Age</code>, <code>TotalSpending</code>, <code>TotalPurchases</code></li>
  <li>Outlier handling: capping selected numeric features; special rule for <code>Age</code> &gt; 100</li>
</ul>

<hr/>

<h2 id="analysis">Analysis Workflow</h2>
<ol>
  <li><strong>Data Cleaning</strong>: fix inconsistent labels, remove rare/invalid categories, parse numbers/dates.</li>
  <li><strong>Feature Engineering</strong>:
    <ul>
      <li><code>TotalChildren = Kidhome + Teenhome</code></li>
      <li><code>Age = current_year - Year_Birth</code></li>
      <li><code>TotalSpending</code> = sum of product spend columns</li>
      <li><code>TotalPurchases</code> = Web + Catalog + Store transactions</li>
    </ul>
  </li>
  <li><strong>Outlier Treatment</strong>:
    <ul>
      <li>Capping at 1st/99th percentiles for: <code>Income</code>, <code>TotalSpending</code>, <code>TotalPurchases</code></li>
      <li>Removing records where <code>Age &gt; 100</code></li>
    </ul>
  </li>
  <li><strong>Encoding</strong>:
    <ul>
      <li>Ordinal encode <code>Education</code> (High School &lt; Bachelor &lt; Master)</li>
      <li>One-hot encode selected categorical features (exclude <code>Country</code> from encoding if needed for group analysis)</li>
    </ul>
  </li>
  <li><strong>EDA & Hypothesis Tests</strong>:
    <ul>
      <li>Age vs in-store preference (ANOVA)</li>
      <li>Children vs online purchases (t-test)</li>
      <li>Channel cannibalization (correlations)</li>
      <li>US vs Rest of World total purchases (t-test)</li>
    </ul>
  </li>
</ol>

<hr/>

<h2 id="visualizations">Visualizations</h2>
<ul>
  <li><strong>Distributions & Outliers</strong>: histograms and boxplots for Income, TotalSpending, TotalPurchases, Age</li>
  <li><strong>Correlation Heatmap</strong>: numeric features to spot relationships</li>
  <li><strong>Business Questions</strong>:
    <ul>
      <li>Top/low revenue products (bar charts by product spend)</li>
      <li>Age vs last campaign acceptance (scatter/line with smoothing)</li>
      <li>Country with highest last campaign acceptance (ranked bar chart)</li>
      <li>Children vs total expenditure (scatter by TotalChildren)</li>
      <li>Complaints by education level in last 2 years (bar chart)</li>
    </ul>
  </li>
</ul>

<hr/>

<h2 id="results">Results & Insights</h2>
<ul>
  <li>Summary of how age groups differ in channel preferences</li>
  <li>Evidence on whether children at home increase online purchasing</li>
  <li>Any channel cannibalization patterns among store/web/catalog</li>
  <li>Country-level highlights (e.g., US vs ROW purchases)</li>
  <li>Top revenue-contributing product categories</li>
</ul>

<hr/>

<h2 id="conclusion">Conclusion</h2>
<p>
  The analysis provides actionable insights for marketing strategy, channel mix,
  and targeting. It highlights segments with higher response to campaigns and
  surfaces opportunities to optimize promotions and product focus.
</p>

<hr/>

<h2 id="usage">Usage</h2>
<ol>
  <li>Place raw data in <code>data/</code></li>
  <li>Run cleaning and feature scripts or the notebook</li>
  <li>Open generated plots and summary tables for insights</li>
</ol>

<hr/>

</body>
</html>
