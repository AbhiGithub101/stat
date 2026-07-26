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

#### Bonus - a cleaner look using cmap, fmt, mask, and center

```python
import numpy as np

mask = np.triu(np.ones_like(cdf, dtype=bool))  # hide the
                                   # repeated upper-triangle half

sns.heatmap(data=cdf, annot=True, cmap='coolwarm', fmt='.2f',
            mask=mask, center=0)
plt.show()
```

<figure><img src="../../.gitbook/assets/18_heatmap_masked.png" alt=""><figcaption></figcaption></figure>

***

### Conclusion

Sleep Duration and Quality of Sleep have a very strong positive correlation (0.88) - sleeping longer generally means better sleep quality. Stress Level is strongly negatively correlated with both Sleep Duration (-0.81) and Quality of Sleep (-0.90) - more stress means less and worse sleep. Age has only a moderate relationship with these variables (0.34 to 0.47), meaning age plays a smaller role compared to stress in determining sleep outcomes in this dataset.

***

### Parameters Explanation

* `df[[...]].corr()` -> pandas function that computes the correlation between every pair of the selected numeric columns
* `sns.heatmap(data=)` -> draws the correlation matrix as a grid of colored squares
* `annot=True` -> displays the actual correlation number inside each square, instead of just color
* `fmt='.2f'` -> controls how many decimal places the annotated numbers show
* `cmap='coolwarm'` -> sets the color scheme (e.g. 'coolwarm' for blue-to-red, 'Reds' for one-directional)
* `center=0` -> anchors the color scale so that 0 correlation sits at the neutral/middle color, making positive vs negative easier to tell apart at a glance
* `mask=mask` -> hides part of the heatmap; here it hides the upper triangle, which is just a mirror of the lower triangle and adds no new information
* `cbar=False` -> removes the color bar/legend strip shown next to the heatmap

## 4. REGRESSION PLOT (LMPLOT)

***

### What is lmplot?

`lmplot` draws scatter points with a fitted regression line. It also shows a confidence interval.

**When to use it:** Use `lmplot` to validate a suspected relationship between numeric columns.

**Real-life example:** Check whether Units Sold predicts total Sales across regions.

***

### Example with Dataset (Adidas US Sales Dataset)

Question: Is there a clear trend between Units Sold and total Sales?

```python
adf = pd.read_excel('Adidas US Sales Datasets.xlsx')
adf['total'] = adf['Price per Unit'] * adf['Units Sold']

g = sns.lmplot(data=adf, x='Units Sold', y='total',
               scatter_kws={'color': 'blue', 'alpha': 0.4},
               line_kws={'color': 'red'}, height=6, aspect=1.3)
g.ax.grid(True)
plt.show()
```

#### Region-wise, using col

```python
g = sns.lmplot(data=adf, x='Units Sold', y='total',
               col='Region', col_wrap=2, height=4, ci=95)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

### Conclusion

Units Sold and total Sales have a strong positive relationship. The pattern holds across regions.

### Parameters Explanation

* `scatter_kws={...}` -> styles the points
* `line_kws={...}` -> styles the fitted line
* `ci=95` -> shows a 95% confidence interval; use `ci=None` to remove it
* `fit_reg=False` -> hides the regression line

## 5. DISPLOT - HISTPLOT

***

### What is displot?

`displot` shows how a numeric column is distributed. Its default `hist` mode groups values into bins.

**When to use it:** Use a histogram to inspect spread, skew, and category differences.

**Real-life example:** Compare the age distribution of Male and Female users.

***

### Example with Dataset (Sleep Health and Lifestyle Dataset)

Question: How is Age distributed by Gender?

```python
sdf = pd.read_csv('Sleep_health_and_lifestyle_dataset.csv')

g = sns.displot(data=sdf, x='Age', bins=20, hue='Gender',
                multiple='stack', height=6, aspect=1.4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

#### Compare groups side by side

```python
sns.displot(data=sdf, x='Age', bins=20, hue='Gender',
            multiple='dodge', height=6, aspect=2)
plt.show()
```

#### Create separate mini-charts

```python
sns.displot(data=sdf, x='Age', bins=20, col='Gender', height=5)
plt.show()
```

### Conclusion

The distribution shows how each group clusters across the age range. Use `dodge` for direct bar-height comparisons.

### Parameters Explanation

* `bins=20` -> sets the number of histogram intervals
* `hue='Gender'` -> colors values by category
* `multiple='stack'` -> stacks category bars
* `multiple='dodge'` -> places category bars side by side

## 6. DISPLOT - KDEPLOT

***

### What is kdeplot?

A KDE plot shows a smooth estimate of a numeric distribution. It avoids choosing histogram bins.

**When to use it:** Use KDE to compare the shape and peaks of group distributions.

**Real-life example:** Compare the age patterns of different customer groups.

***

### Example with Dataset (Sleep Health and Lifestyle Dataset)

Question: What does the Age distribution look like for each Gender?

```python
g = sns.displot(data=sdf, x='Age', kind='kde', hue='Gender',
                fill=True, alpha=0.4, height=6, aspect=1.4)
for ax in g.axes.flat:
    ax.grid(True)
plt.show()
```

### Conclusion

KDE makes peaks and clusters easier to compare than overlapping histogram bars.

### Parameters Explanation

* `kind='kde'` -> switches `displot` to a density curve
* `fill=True` -> shades the area below each curve
* `alpha=0.4` -> makes overlapping curves easier to read

## 7. CATPLOT - OVERVIEW

***

### What is catplot?

`catplot` compares categories using several chart types. It supports `hue`, `row`, and `col` faceting.

**When to use it:** Use `catplot` when one axis contains categories such as Region, Product, or Gender.

### Chart types

* `strip` and `swarm` -> show individual observations
* `box`, `boxen`, and `violin` -> show distribution and spread
* `bar`, `point`, and `count` -> show summaries or frequencies

***

### Individual observations: strip and swarm

```python
sns.catplot(data=adf, x='Sales Method', y='total')
sns.catplot(data=rdf, x='Customer_Type', y='Order_Value_K', kind='swarm')
plt.show()
```

Use `strip` for larger datasets. Use `swarm` for small datasets where every point must remain visible.

### Distribution: box, boxen, and violin

```python
sns.catplot(data=adf, x='Units Sold', kind='box')
sns.catplot(data=adf, x='Units Sold', kind='boxen')
sns.catplot(data=adf, x='Sales Method', y='Units Sold', kind='violin')
plt.show()
```

Use `box` for quartiles and outliers. Use `boxen` for detailed large distributions. Use `violin` for density shape.

### Summaries: bar, point, and count

```python
sns.catplot(data=adf, x='Product', y='total', kind='bar', estimator='sum')
sns.catplot(data=adf, x='Region', y='total', kind='point', estimator='sum')
sns.catplot(data=adf, x='Sales Method', kind='count')
plt.show()
```

`bar` and `point` summarize numeric values. `count` shows the number of rows in each category.

### Parameters Explanation

* `kind='...'` -> selects the categorical chart type
* `hue='col'` -> compares a second category through color
* `dodge=True` -> separates hue groups within each category
* `estimator='sum'` -> summarizes values as totals
* `errorbar=None` -> removes confidence intervals from summary plots
