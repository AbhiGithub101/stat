# Seaborn New

## SEABORN - COMPLETE NOTES

Seaborn is an advanced data visualization library built on top of Matplotlib. It makes it easier to create attractive, statistical charts with extra informations , and works directly with pandas DataFrames.

Plots covered in this document:

1. relplot (relational plot) -> scatter, line
2. Correlation Heatmap
3. Regression Plot (lmplot)
4. displot (distribution plot) -> histplot, kdeplot
5. catplot (categorical plot) -> strip, swarm, box, boxen, bar, voilin, point, count

#### Install Seaborn:

Write this in your terminal

```python
pip install seaborn
```

#### Import Libraries

```py
import numpy as np 
import pandas as pd 
import matplotlib.pyplot as plt 
import seaborn as sns
```

#### Datasets used in this document:

{% file src="../../.gitbook/assets/relplot data.csv" %}

{% file src="../../.gitbook/assets/Adidas US Sales Datasets.xlsx" %}

{% file src="../../.gitbook/assets/Sleep_health_and_lifestyle_dataset.csv" %}

## 1. RELPLOT - SCATTER

***

### What is relplot?

relplot ("relational plot") is a high-level Seaborn function used to visualize the relationship between two numeric variables. Unlike plain matplotlib, relplot can automatically split the data into different colors, sizes, shapes, or even separate mini-charts (rows/columns) based on other columns in your dataset - all in one function call.

relplot offers two kinds of plots:

* scatter plot (default)
* line plot (kind='line')

**When to use it:** Use relplot's scatter mode when you want to see if two numeric columns are related to each other, AND you also want to break that relationship down by category (e.g. by customer type, region, or day) without writing a separate chart for each category.

**Real-life example**: A food delivery company checking if faster delivery time leads to higher customer ratings, and whether this pattern differs between Premium and Regular customers.

***

### Example (using the relplot\_data.csv dataset)

Since Seaborn is designed to work with DataFrames (not plain Python lists), our "simple" example here uses the small food delivery dataset directly.

Question: Does Delivery Time have a relationship with Customer Rating?

```python
df = pd.read_csv('relplot_data.csv')

sns.relplot(data=df,
            x='Delivery_Time_Min',
            y='Customer_Rating')
plt.show()
```

<figure><img src="../../.gitbook/assets/01_relplot_scatter_simple.png" alt=""><figcaption></figcaption></figure>

Delivery time and Customer rating show a negative relationship (correlation \~ -0.94) - as delivery time increases, rating drops.

***

### Adding Segmentation (hue, palette, size, style, row, col)

This is where relplot goes beyond a normal scatter plot - you can split the same chart by category using these parameters:

#### Segmentation - hue (color by category)

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', hue='Customer_Type')
plt.show()
```

<figure><img src="../../.gitbook/assets/02_relplot_scatter_hue.png" alt=""><figcaption></figcaption></figure>

Regular customers often experience longer delivery times than Premium customers, which is likely why Regular customers give noticeably lower ratings.

#### Segmentation - hue with a custom palette (control exact colors)

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', hue='Customer_Type', palette={'Premium':'green','Regular':'red'})
plt.show()
```

<figure><img src="../../.gitbook/assets/03_relplot_scatter_palette.png" alt=""><figcaption></figcaption></figure>

#### Segmentation - size (bubble size by a numeric column)

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', hue='Customer_Type', palette={'Premium':'green','Regular':'red'}, size='Customer_Rating', sizes=(50,250))
plt.show()
```

<figure><img src="../../.gitbook/assets/04_relplot_scatter_size.png" alt=""><figcaption></figcaption></figure>

#### Segmentation - style (different marker shapes by category)

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', hue='Customer_Type', palette={'Premium':'green','Regular':'red'}, size='Customer_Rating', sizes=(50,250), style='Customer_Type')
plt.show()
```

<figure><img src="../../.gitbook/assets/05_relplot_scatter_style.png" alt=""><figcaption></figcaption></figure>

#### Segmentation - col (separate mini-charts side by side)

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', hue='Customer_Type', palette={'Premium':'green','Regular':'red'}, col='Day_Type')
plt.show()
```

<figure><img src="../../.gitbook/assets/06_relplot_scatter_col.png" alt=""><figcaption></figcaption></figure>

#### Segmentation - row + col together (a full grid of mini-charts)

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', hue='Customer_Type', palette={'Premium':'green','Regular':'red'}, col='Day_Type', row='Time_Slot')
plt.show()
```

<figure><img src="../../.gitbook/assets/07_relplot_scatter_rowcol.png" alt=""><figcaption></figcaption></figure>

***

### Example with Dataset (Adidas US Sales Dataset)

Question: Does Units Sold have a relationship with total Sales?

```python
adf = pd.read_excel('Adidas US Sales Datasets.xlsx')
adf['total'] = adf['Price per Unit'] * adf['Units Sold']

sns.relplot(data=adf, x='Units Sold', y='total')
plt.show()
```

<figure><img src="../../.gitbook/assets/11_relplot_scatter_adidas.png" alt=""><figcaption></figcaption></figure>

#### Region-wise, using hue

```python
sns.relplot(data=adf, x='Units Sold', y='total', hue='Region')
plt.show()
```

<figure><img src="../../.gitbook/assets/12_relplot_scatter_adidas_region.png" alt=""><figcaption></figcaption></figure>

#### Region-wise, as separate mini-charts using col

```python
sns.relplot(data=adf, x='Units Sold', y='total', col='Region', col_wrap=2, hue='Region')
plt.show()
```

<figure><img src="../../.gitbook/assets/13_relplot_scatter_adidas_colregion.png" alt=""><figcaption></figcaption></figure>

***

### Conclusion

Units Sold and total Sales show a strong positive relationship across every region - as more units are sold, total sales rise proportionally. Splitting the chart by Region (using col) confirms this pattern holds consistently across all regions, not just overall, which is a good sign that "Units Sold" is a reliable driver of "Sales" everywhere Adidas operates.

***

### Parameters Explanation

* `sns.relplot(data=, x=, y=)` -> plots x vs y as scatter points (default kind), works directly on a DataFrame
* `hue='col'` -> colors the points by a category column
* `palette={...}` -> assigns an exact color to each category (dict), or a named color scheme (e.g. palette='Reds')
* `size='col'` -> changes point size based on a numeric column's value
* `sizes=(min,max)` -> controls the actual pixel size range used for the size parameter
* `style='col'` -> uses a different marker shape for each category
* `col='col'` -> splits the data into separate mini-charts arranged in columns, one per category
* `row='col'` -> splits the data into separate mini-charts arranged in rows, one per category
* `col_wrap=2` -> wraps columns onto a new row after this many mini-charts (keeps a grid layout readable when there are many categories)

## 2. RELPLOT - LINE

***

### What is relplot (line mode)?

Setting kind='line' in relplot draws a line chart instead of a scatter chart - connecting values in order to show a trend. Unlike a plain matplotlib line chart, if there are multiple rows sharing the same x-value, Seaborn automatically summarizes them (by default, using the average) and can even shade a confidence interval around the line.

**When to use it:** Use relplot's line mode when you want to see a pattern or trend over time or over a sequence, especially when your data has repeated x-values (like the same year/month appearing multiple times) that need to be summarized first.

**Real-life example:** Tracking a company's average or total revenue trend year over year, or a delivery service's average customer rating trend across delivery times.

***

### Example (using relplot\_data.csv)

By default, a relplot line chart uses the AVERAGE to summarize values that share the same x-position:

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating',
            kind='line')
plt.show()
```

<figure><img src="../../.gitbook/assets/08_relplot_line_simple.png" alt=""><figcaption></figcaption></figure>

#### You can change what summary statistic is used with estimator

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', kind='line', estimator='sum')
plt.show()
```

<figure><img src="../../.gitbook/assets/09_relplot_line_sum.png" alt=""><figcaption></figcaption></figure>

#### Adding hue to compare trends between categories

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating', kind='line', hue='Customer_Type')
plt.show()
```

<figure><img src="../../.gitbook/assets/10_relplot_line_hue.png" alt=""><figcaption></figcaption></figure>

***

### Example with Dataset (Adidas US Sales Dataset)

Question: What is the yearly sales trend for Adidas?

```python
adf['Invoice Date'] = pd.to_datetime(adf['Invoice Date'], format='%Y-%m-%d')
adf['Year'] = adf['Invoice Date'].dt.year

sns.relplot(data=adf, x='Year', y='total', kind='line')
plt.show()
```

<figure><img src="../../.gitbook/assets/14_relplot_line_adidas_year.png" alt=""><figcaption></figcaption></figure>

#### Region-wise trend using hue

```python
sns.relplot(data=adf, x='Year', y='total', kind='line', hue='Region')
plt.show()
```

<figure><img src="../../.gitbook/assets/15_relplot_line_adidas_year_region.png" alt=""><figcaption></figcaption></figure>

#### Total sales (not average) using estimator='sum'

```python
sns.relplot(data=adf, x='Year', y='total', kind='line', hue='Region', estimator='sum')
plt.show()
```

<figure><img src="../../.gitbook/assets/16_relplot_line_adidas_year_sum.png" alt=""><figcaption></figcaption></figure>

***

### Conclusion

Total Adidas revenue grew sharply from 2020 (\~24.2M) to 2021 (\~95.9M). Note that this jump is partly because the dataset only has 1 month of 2020 data (January) versus a full year of 2021 data, which is an important thing to check before concluding "sales grew 4x" - always confirm how much data exists for each x-value before trusting a line trend built with estimator='sum'.

***

### Parameters Explanation

* `kind='line'` -> switches relplot from scatter to a line chart
* `estimator='sum'` -> changes how repeated x-values are summarized; default is 'mean' (average). Other options include 'median', or a custom function
* `errorbar=None` -> removes the shaded confidence interval band that appears around the line by default

(hue, palette, col, row are common parameters - already explained in the Relplot - Scatter section above)

## COMMON FUNCTIONS / PARAMETERS USED ACROSS SEABORN PLOTS

These parameters show up again and again across relplot, catplot, and displot. Learn them once here, and just watch for which ones each chart type supports.

* `data=df` -> the DataFrame your chart pulls columns from
* `x=, y=` -> which columns go on each axis
* `hue='col'` -> splits/colors data by a category column
* `palette={...} / 'name'` -> controls the exact colors used for hue categories (dict for exact colors, or a named palette like 'Reds', 'Blues')
* `col='col' / row='col'` -> creates a grid of separate mini-charts, one per category, arranged in columns/rows
* `col_wrap=2` -> wraps the column grid onto new rows after this many charts, keeps large grids readable
* `height=5 / aspect=1.3` -> control the size and width-to-height ratio of each mini-chart (note: this replaces plt.figure(figsize=...) for Seaborn's "figure-level" functions like relplot/catplot/displot/lmplot)
* `estimator='mean'/'sum'` -> the summary statistic used when multiple rows share the same x-value (used in line and bar-style charts)
* `errorbar=None` -> removes the confidence interval/error bar shown by default around lines and bars
* `plt.show()` -> still needed at the end to render the chart, same as in matplotlib

Note: sns.relplot(), sns.catplot(), and sns.displot() are all "figure-level" functions - they use height/aspect instead of plt.figure(figsize=...), and they return a FacetGrid object (often stored as g) rather than drawing directly like plt.scatter() does.

## 3. CORRELATION HEATMAP

***

### What is a Correlation Heatmap?

Correlation measures how strongly two numerical variables are related, on a scale from -1 to +1:

* +1 -> strong positive relationship (both rise together)
* -1 -> strong negative relationship (one rises, other falls)
* 0 -> no real relationship

A correlation heatmap is a grid of colored squares that represents these correlation values visually - instead of reading a table of numbers, you interpret color intensity. Darker colors mean a stronger relationship (positive or negative), while light/neutral colors mean a weak or no relationship.

**When to use it:** Use a correlation heatmap when you have several numeric columns and want to quickly spot which pairs are strongly related, detect multicollinearity (columns that carry almost the same information), or find which features might be important for further analysis.

**Real-life example:** Checking whether Hours\_Studied strongly correlates with Marks (likely a dark positive color), or whether Speed strongly relates to Travel\_Time (likely a dark negative color) - both without manually comparing every pair of numbers.

***

### Example with Dataset (Sleep Health and Lifestyle Dataset)

Question: How strongly are Sleep Duration, Quality of Sleep, Stress Level, and Age related to each other?

```python
df = pd.read_csv('Sleep_health_and_lifestyle_dataset.csv')

cdf = df[['Sleep Duration','Quality of Sleep','Stress Level','Age']].corr()
cdf

sns.heatmap(data=cdf, annot=True)
plt.show()
```

<figure><img src="../../.gitbook/assets/17_heatmap_simple.png" alt=""><figcaption></figcaption></figure>

***

### Conclusion

Sleep Duration and Quality of Sleep have a very strong positive correlation (0.88) - sleeping longer generally means better sleep quality. Stress Level is strongly negatively correlated with both Sleep Duration (-0.81) and Quality of Sleep (-0.90) - more stress means less and worse sleep. Age has only a moderate relationship with these variables (0.34 to 0.47), meaning age plays a smaller role compared to stress in determining sleep outcomes in this dataset.

***

### Parameters Explanation

* `df[[...]].corr()` -> pandas function that computes the correlation between every pair of the selected numeric columns
* `sns.heatmap(data=)` -> draws the correlation matrix as a grid of colored squares
* `annot=True` -> displays the actual correlation number inside each square, instead of just color

## 4. REGRESSION PLOT (LMPLOT)

***

### What is lmplot?

`lmplot` draws scatter points with a fitted regression line and confidence interval.

**When to use it:** Use it to inspect a numeric relationship and its trend.

### Simple example (Adidas US Sales Dataset)

Question: Is there a trend between Units Sold and total Sales?

```python
adf = pd.read_excel('Adidas US Sales Datasets.xlsx')
adf['total'] = adf['Price per Unit'] * adf['Units Sold']

g = sns.lmplot(
    data=adf, x='Units Sold', y='total',
    scatter_kws={'color': 'blue', 'alpha': 0.4},
    line_kws={'color': 'red'}, height=6, aspect=1.3
)
g.ax.grid(True)
plt.show()
```

\[IMAGE: 19\_lmplot\_simple.png]

### Example by Region

```python
g = sns.lmplot(
    data=adf, x='Units Sold', y='total', col='Region', col_wrap=2,
    scatter_kws={'color': 'blue', 'alpha': 0.3},
    line_kws={'color': 'red'}, height=4, ci=95
)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 20\_lmplot\_region.png]

### Parameters explanation

* `scatter_kws={...}` — styles points.
* `line_kws={...}` — styles the trend line.
* `ci=None` — removes the confidence interval.

## 5. DISPLOT - HISTPLOT

***

### What is displot?

`displot` shows how numeric values are distributed. Its default mode is a histogram.

### Stacked histogram

```python
sdf = pd.read_csv('Sleep_health_and_lifestyle_dataset.csv')
g = sns.displot(data=sdf, x='Age', bins=20, hue='Gender',
                multiple='stack', height=6, aspect=1.4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 21\_displot\_hist\_stack.png]

### Side-by-side histogram

```python
g = sns.displot(data=sdf, x='Age', bins=20, hue='Gender',
                multiple='dodge', height=6, aspect=2)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 22\_displot\_hist\_dodge.png]

### Separate charts by Gender

```python
g = sns.displot(data=sdf, x='Age', bins=20, col='Gender', height=5)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 23\_displot\_hist\_col.png]

* `multiple='stack'` — stacks category bars.
* `multiple='dodge'` — places category bars side by side.

## 6. DISPLOT - KDEPLOT

***

### What is a KDE plot?

A KDE plot shows a smooth estimate of a numeric distribution.

```python
g = sns.displot(data=sdf, x='Age', kind='kde', hue='Gender',
                fill=True, alpha=0.4, height=6, aspect=1.4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 24\_displot\_kde.png]

* `kind='kde'` — uses density curves.
* `fill=True` — shades each curve.

## 7. CATPLOT - OVERVIEW

***

### What is catplot?

`catplot` compares values across categories. It supports strip, swarm, box, boxen, bar, violin, point, and count plots.

### 7a. CATPLOT - STRIP

```python
g = sns.catplot(data=adf, x='Sales Method', y='total', height=6, aspect=1.3)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 25\_catplot\_strip\_simple.png]

```python
g = sns.catplot(data=adf, x='Sales Method', y='total', hue='Region',
                dodge=True, height=6, aspect=2)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 26\_catplot\_strip\_hue.png]

### 7b. CATPLOT - SWARM

```python
rdf = pd.read_csv('relplot_data.csv')
g = sns.catplot(data=rdf, x='Customer_Type', y='Order_Value_K',
                height=6, aspect=1.3)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 27\_catplot\_swarm\_strip\_compare.png]

```python
g = sns.catplot(data=rdf, x='Customer_Type', y='Order_Value_K',
                kind='swarm', height=6, aspect=1.3)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 28\_catplot\_swarm.png]

### 7c. CATPLOT - BOX

```python
g = sns.catplot(data=adf, x='Units Sold', kind='box', height=5, aspect=1.6)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 29\_catplot\_box\_simple.png]

```python
g = sns.catplot(data=adf, x='Units Sold', kind='box',
                col='Product', col_wrap=2, height=4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 30\_catplot\_box\_product.png]

### 7d. CATPLOT - BOXEN

```python
g = sns.catplot(data=adf, x='Units Sold', kind='boxen', height=5, aspect=1.6)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 31\_catplot\_boxen\_simple.png]

```python
g = sns.catplot(data=adf, x='Units Sold', kind='boxen',
                col='Sales Method', height=4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 32\_catplot\_boxen\_salesmethod.png]

### 7e. CATPLOT - BAR

```python
g = sns.catplot(data=adf, x='Product', y='total', kind='bar',
                height=5.5, aspect=2)
for ax in g.axes.flat:
    ax.grid(True)
    plt.setp(ax.get_xticklabels(), rotation=45, ha='right')
plt.show()
```

\[IMAGE: 33\_catplot\_bar\_simple.png]

```python
g = sns.catplot(data=adf, x='Product', y='total', kind='bar',
                hue='Region', estimator='sum', errorbar=None,
                height=5.5, aspect=2)
for ax in g.axes.flat:
    ax.grid(True)
    plt.setp(ax.get_xticklabels(), rotation=45, ha='right')
plt.show()
```

\[IMAGE: 34\_catplot\_bar\_sum\_region.png]

### 7f. CATPLOT - VIOLIN

```python
g = sns.catplot(data=adf, x='Units Sold', kind='violin',
                fill=False, height=5, aspect=1.6)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 35\_catplot\_violin\_simple.png]

```python
g = sns.catplot(data=adf, x='Sales Method', y='Units Sold',
                kind='violin', height=5.5, aspect=1.5)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 36\_catplot\_violin\_salesmethod.png]

### 7g. CATPLOT - POINT

```python
g = sns.catplot(data=adf, x='Region', y='total', kind='point',
                height=5.5, aspect=1.5)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 37\_catplot\_point\_simple.png]

```python
g = sns.catplot(data=adf, x='Region', y='total', kind='point',
                estimator='sum', height=5.5, aspect=1.5)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 38\_catplot\_point\_sum.png]

### 7h. CATPLOT - COUNT

```python
g = sns.catplot(data=adf, x='Sales Method', kind='count',
                height=5.5, aspect=1.4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 39\_catplot\_count\_simple.png]

```python
g = sns.catplot(data=adf, x='Sales Method', kind='count', hue='Region',
                col='Retailer', col_wrap=2, height=4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

\[IMAGE: 40\_catplot\_count\_retailer.png]

***

### Plot notes and parameters

#### Regression plot

Use `lmplot` when a scatter plot suggests a numeric relationship. The fitted line shows the direction of the relationship. The shaded band shows uncertainty.

* `sns.lmplot(data=, x=, y=)` — draws points with a fitted line.
* `scatter_kws={...}` — styles the points.
* `line_kws={...}` — styles the fitted line.
* `ci=95` — shows a 95% confidence interval.
* `ci=None` — removes the confidence interval.
* `fit_reg=False` — hides the fitted line.

#### Histplot

Use a histogram to inspect spread, skew, and category differences. Use `stack` to inspect totals. Use `dodge` to compare category heights.

* `sns.displot(data=, x=)` — draws a histogram by default.
* `bins=20` — sets the number of intervals.
* `hue='Gender'` — colors values by category.
* `multiple='stack'` — stacks category bars.
* `multiple='dodge'` — places category bars side by side.
* `col='Gender'` — creates separate mini-charts.

#### KDE plot

Use KDE to compare distribution shapes and peaks. It provides a smoother alternative to overlapping histograms.

* `kind='kde'` — switches `displot` to density curves.
* `fill=True` — shades the area below each curve.
* `alpha=0.4` — makes overlapping curves easier to read.

#### Categorical plots

Use `strip` and `swarm` to show individual observations. Use `box`, `boxen`, and `violin` for distribution shape. Use `bar`, `point`, and `count` for summaries.

* `jitter=True` — spreads nearby strip-plot points.
* `dodge=True` — separates hue groups within each category.
* `kind='swarm'` — prevents dots from overlapping.
* `size=5` — controls swarm-point size.
* `kind='box'` — shows quartiles, median, and outliers.
* `kind='boxen'` — shows detailed percentile ranges for large datasets.
* `kind='violin'` — shows density shape and spread.
* `fill=False` — draws box or violin outlines without solid fill.
* `kind='bar'` — summarizes numeric data by category.
* `kind='point'` — shows connected category summaries.
* `kind='count'` — counts rows in each category.
* `estimator='sum'` — summarizes numeric values as totals.
* `errorbar=None` — removes uncertainty bars.
* `linestyles='--'` — uses dashed lines between point-plot values.
