# Seaborn New

{% embed url="https://youtu.be/W1Uss0yb1rs?si=xoCZIt9V5bKCg5sL" %}

## SEABORN - COMPLETE NOTES

Seaborn is an advanced data visualization library built on top of Matplotlib. It makes it easier to create attractive, statistical charts with extra informations , and works directly with pandas DataFrames.

**Plots covered in this document:**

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

**relplot offers two kinds of plots:**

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

Delivery time and Customer rating show a negative relationship - as delivery time increases, rating drops.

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

### ADDING GRIDLINES TO SEABORN CHARTS - 3 WAYS

None of the chart examples in this document use gridlines by default, to keep the code as simple as possible. But if you do want gridlines on any chart, here are the 3 ways to add them, and when to use each one.

#### Way 1 - plt.grid() (for a single chart, no col/row)

The simplest option. Just add one line after your plot, before plt.show(). Works only when the chart has ONE panel (no col= or row= used).

```python
sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating')
plt.grid(True)
plt.show()
```

**When to use it:** Quick one-off charts with a single panel. This is the easiest option, so start here unless your chart uses col/row.

#### Way 2 - looping through g.axes.flat (for charts with col/row)

When a chart uses col= or row=, Seaborn draws MULTIPLE mini-charts (subplots) at once. plt.grid() alone would only affect the last one drawn, so instead we loop through every subplot and turn the grid on for each one individually.

```python
g = sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating',
```

* col='Day\_Type')

```python
for ax in g.axes.flat:   # go through every mini-chart, one by one
    ax.grid(True)         # turn grid on for THIS mini-chart

plt.show()
```

**When to use it:** Any chart using col= or row= (facet grids), since a single plt.grid() call cannot reach every subplot.

#### Way 3 - sns.set\_style("whitegrid") (for every chart, globally)

This sets gridlines as the default style for EVERY chart drawn after this line, for the rest of your notebook - you don't need to add anything to individual charts anymore.

```python
sns.set_style("whitegrid")   # call this once, near the top

sns.relplot(data=df, x='Delivery_Time_Min', y='Customer_Rating')
plt.show()   # this chart now has a grid automatically

sns.catplot(data=df, x='Customer_Type', y='Order_Value_K')
plt.show()   # this one does too, without adding anything extra
```

**When to use it:** When you want gridlines on ALL your charts and don't want to repeat plt.grid() or the loop every single time. Downside: it changes the look of every chart from that point on, not just one - so use Way 1 or Way 2 instead if you only want a grid on one specific chart.

Other built-in styles you can pass to sns.set\_style(): 'darkgrid' -> grey background + white grid lines (this is Seaborn's own default look, even without calling set\_style() at all) 'whitegrid' -> white background + grey grid lines 'white' -> white background, no grid at all 'dark' -> grey background, no grid 'ticks' -> white background, no grid, small axis tick marks

**Quick rule of thumb:**&#x20;

Single chart, just this one -> Way 1 (plt.grid())&#x20;

Chart with col= or row= -> Way 2 (the axes loop)&#x20;

Want grid on every chart from now -> Way 3 (sns.set\_style)

### 3. CORRELATION HEATMAP

#### What is a Correlation Heatmap?

Correlation measures how strongly two numerical variables are related, on a scale from -1 to +1:

* +1 -> strong positive relationship (both rise together)
* -1 -> strong negative relationship (one rises, other falls)
* 0 -> no real relationship

A correlation heatmap is a grid of colored squares that represents these correlation values visually - instead of reading a table of numbers, you interpret color intensity. Darker colors mean a stronger relationship (positive or negative), while light/neutral colors mean a weak or no relationship.

**When to use it:** Use a correlation heatmap when you have several numeric columns and want to quickly spot which pairs are strongly related, detect multicollinearity (columns that carry almost the same information), or find which features might be important for further analysis.

**Real-life example:** Checking whether Hours\_Studied strongly correlates with Marks (likely a dark positive color), or whether Speed strongly relates to Travel\_Time (likely a dark negative color) - both without manually comparing every pair of numbers.

#### Example with Dataset (Sleep Health and Lifestyle Dataset)

Question: How strongly are Sleep Duration, Quality of Sleep, Stress Level, and Age related to each other?

```python
df = pd.read_csv('Sleep_health_and_lifestyle_dataset.csv')

cdf = df[['Sleep Duration','Quality of Sleep','Stress Level','Age']].corr()
cdf

sns.heatmap(data=cdf, annot=True)
plt.show()
```

<figure><img src="../../.gitbook/assets/17_heatmap_simple.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

Sleep Duration and Quality of Sleep have a very strong positive correlation (0.88) - sleeping longer generally means better sleep quality. Stress Level is strongly negatively correlated with both Sleep Duration (-0.81) and Quality of Sleep (-0.90) - more stress means less and worse sleep. Age has only a moderate relationship with these variables (0.34 to 0.47), meaning age plays a smaller role compared to stress in determining sleep outcomes in this dataset.

#### Parameters Explanation

* df\[\[...]].corr() -> pandas function that computes the correlation between every pair of the selected numeric columns
* sns.heatmap(data=) -> draws the correlation matrix as a grid of colored squares
* annot=True -> displays the actual correlation number inside each square, instead of just color
* fmt='.2f' -> controls how many decimal places the annotated numbers show
* cmap='coolwarm' -> sets the color scheme (e.g. 'coolwarm' for blue-to-red, 'Reds' for one-directional)
* center=0 -> anchors the color scale so that 0 correlation sits at the neutral/middle color, making positive vs negative easier to tell apart at a glance
* mask=mask -> hides part of the heatmap; here it hides the upper triangle, which is just a mirror of the lower triangle and adds no new information
* cbar=False -> removes the color bar/legend strip shown next to the heatmap

### 4. REGRESSION PLOT (lmplot)

#### What is lmplot?

lmplot ("linear model plot") draws a scatter plot AND automatically fits a straight regression (trend) line through the points, along with a shaded confidence interval band around that line. It answers the question "if this relationship were a straight line, what would it look like, and how confident are we in it?"

**When to use it:** Use lmplot when you already suspect two numeric variables are related (e.g. from a scatter plot) and you want to visually confirm the direction and strength of that relationship with a fitted trend line, optionally split across categories.

**Real-life example:** Estimating how strongly Units Sold predicts total Sales for a business, or whether Advertising Spend has a clear upward trend with Revenue.

#### Example (Adidas US Sales Dataset)

Question: Is there a clear trend line between Units Sold and total Sales?

```python
adf = pd.read_excel('Adidas US Sales Datasets.xlsx')
adf['total'] = adf['Price per Unit'] * adf['Units Sold']

g = sns.lmplot(data=adf, x='Units Sold', y='total',
                scatter_kws={'color':'blue', 'alpha':0.4},
                line_kws={'color':'red'},
                height=6, aspect=1.3)
g.ax.set_title('Units Sold vs Total Sales (with Regression Line)')
plt.show()
```

<figure><img src="../../.gitbook/assets/19_lmplot_simple.png" alt=""><figcaption></figcaption></figure>

The red line is the fitted trend line, and the lighter shaded band around it is the 95% confidence interval - the range where the "true" line most likely sits.

#### Example with Dataset (Adidas US Sales Dataset, split by Region)

Question: Does this Units Sold vs Sales trend hold true across every region, or only in some?

```python
g = sns.lmplot(data=adf, x='Units Sold', y='total',
                scatter_kws={'color':'blue', 'alpha':0.3},
                line_kws={'color':'red'},
                col='Region', col_wrap=2, height=4,
                ci=95)

plt.show()
```

<figure><img src="../../.gitbook/assets/20_lmplot_region.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

The overall correlation between Units Sold and total Sales is strongly positive (\~0.92). Breaking it down by region confirms this holds everywhere: Northeast has the strongest relationship (\~0.97), followed by West (\~0.92) and Midwest (\~0.92), while South is comparatively the weakest, though still strongly positive (\~0.89). This tells us Units Sold is a reliable predictor of Sales across every region, with Northeast being the most consistent/predictable market.

#### Parameters Explanation

* sns.lmplot(data=, x=, y=) -> draws a scatter plot with a fitted regression line and confidence band
* scatter\_kws={...} -> a dictionary of matplotlib scatter settings applied to the points (e.g. color, alpha) - lets you style the dots separately from the line
* line\_kws={...} -> a dictionary of matplotlib line settings applied to the regression line itself (e.g. color)
* ci=95 / ci=None -> sets the confidence interval percentage shown around the line, or removes the shaded band entirely if set to None
* fit\_reg=True/False -> whether to draw the regression line at all; False shows only the scatter points

(hue, col, row, col\_wrap, height, aspect are common parameters - already explained in the "Common Functions" section above)

### 5. DISPLOT - HISTPLOT

#### What is displot?

displot ("distribution plot") is Seaborn's figure-level function for showing how a single numeric column is distributed - similar to matplotlib's histogram, but with built-in support for splitting by category (hue), multiple display styles, and a smoother "density curve" option (kdeplot).

displot offers two main kinds:

* histplot (default) -> a histogram with bins, like matplotlib's
* kdeplot (kind='kde') -> a smooth curve showing the estimated shape of the distribution, without bins

**When to use histplot:** Use it when you want to see how a numeric column is spread out (normal, left-skewed, right-skewed) AND compare that spread across different categories at the same time, without building separate histograms manually.

**Real-life example:** Comparing the age distribution of Male vs Female users on a health app to see if one gender skews older or younger.

#### Example (Sleep Health and Lifestyle Dataset)

Question: How is Age distributed, and does it differ by Gender?

```python
sdf = pd.read_csv('Sleep_health_and_lifestyle_dataset.csv')

my_bins = range(25, 65, 5)   # clean bin edges: 25,30,35...60

g = sns.displot(data=sdf, x='Age', bins=my_bins, hue='Gender', multiple='stack')

for ax in g.axes.flat:
    ax.set_xticks(my_bins)   # align ticks with bin edges

plt.show()
```

<figure><img src="../../.gitbook/assets/21_displot_hist_stack.png" alt=""><figcaption></figcaption></figure>

multiple='stack' places one gender's bars on top of the other's, so you can see both the individual and combined total at each age.

#### Example with Dataset (Sleep Health and Lifestyle Dataset)

Question: How do the two genders' age distributions compare side-by-side instead of stacked?

```python
g = sns.displot(data=sdf, x='Age', bins=my_bins, hue='Gender',
                 multiple='dodge', aspect=2, height=6)

for ax in g.axes.flat:
    ax.set_xticks(my_bins)

plt.show()
```

<figure><img src="../../.gitbook/assets/22_displot_hist_dodge.png" alt=""><figcaption></figcaption></figure>

multiple='dodge' places each gender's bar side-by-side at every age instead of stacking them, making it easier to compare exact heights.

#### Bonus - splitting into separate mini-charts using col:

```python
g = sns.displot(data=sdf, x='Age', bins=my_bins, col='Gender', height=5)

for ax in g.axes.flat:
    ax.set_xticks(my_bins)

plt.show()
```

<figure><img src="../../.gitbook/assets/23_displot_hist_col.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

Female average age is 47.4 (median 50.0) versus Male average age of 37.1 (median 38.0) - females in this dataset skew noticeably older than males. The dodge view makes this gap easy to see: male bars are concentrated more toward the younger end, while female bars are shifted toward the 45-59 range.

#### Parameters Explanation

* sns.displot(data=, x=) -> plots the distribution of one numeric column as a histogram (default)
* bins=20 -> number of bins the data is split into
* hue='col' -> splits the histogram by category, using different colors
* multiple='stack' -> stacks each hue category's bars on top of each other at every bin
* multiple='dodge' -> places each hue category's bars side by side at every bin instead of stacking

(col, row, col\_wrap, height, aspect are common parameters - already explained in the "Common Functions" section above)

### 6. DISPLOT - KDEPLOT

#### What is kdeplot?

A KDE (Kernel Density Estimate) plot shows the distribution of a numeric column as a smooth curve instead of blocky bars. It estimates the "shape" of the data - where values are dense (common) versus sparse (rare) - without needing to choose a number of bins.

**When to use it:** Use kdeplot when you want a cleaner, smoother view of a distribution's shape than a histogram gives, especially useful when comparing multiple groups' distributions on the same chart, since overlapping smooth curves are often easier to read than overlapping bars.

**Real-life example:** Comparing the smooth "shape" of income distribution between two cities, or comparing test score distributions between two schools without the visual clutter of overlapping bar edges.

#### Simple Example (Sleep Health and Lifestyle Dataset)

Question: What does the smooth shape of the Age distribution look like for each Gender?

```python
g = sns.displot(data=sdf, x='Age', kind='kde', hue='Gender',height=6, aspect=1.4, fill=True, alpha=0.4)
plt.show()
```

<figure><img src="../../.gitbook/assets/24_displot_kde.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

The KDE curves confirm the same story as the histogram, but more clearly: the Male curve peaks earlier (around the low-to-mid 30s) while the Female curve peaks later (around the high 40s to 50s), with a visible second bump near 55-59. This suggests two somewhat distinct age clusters within the female group, something that was harder to notice in the blocky stacked histogram.

#### Parameters Explanation

* kind='kde' -> switches displot from a histogram to a smooth density curve
* fill=True -> shades the area under the curve instead of showing just an outline
* alpha=0.4 -> controls transparency of the filled area, useful when curves overlap

(hue, height, aspect are common parameters - already explained in the "Common Functions" section above)

### 7. CATPLOT - OVERVIEW

#### What is catplot?

A catplot ("categorical plot") is Seaborn's figure-level function for visualizing a numeric column against a CATEGORICAL column (like Region, Product, or Gender). It's actually a single entry point to 8 different chart styles, chosen using the kind parameter:

* kind='strip' -> scatter-style dots for categories (default)
* kind='swarm' -> like strip, but dots never overlap
* kind='box' -> box-and-whisker summary per category
* kind='boxen' -> a more detailed version of a box plot
* kind='bar' -> bars showing a summary value per category
* kind='violin' -> a smooth density shape per category
* kind='point' -> a single point + line showing a summary value per category
* kind='count' -> bars showing how many rows fall in each category

**When to use it:** Use catplot whenever your x-axis (or y-axis) is a category, not a continuous number, and you want to compare a numeric value - or simply the count of rows - across those categories, with easy built-in support for further splitting by hue/col/row.

**Real-life example:** Comparing total sales across different sales channels (Online vs Outlet vs In-store), or comparing daily step counts across different BMI categories.

We'll go through each kind='...' option below in this order: strip, swarm, box, boxen, bar, violin, point, count.

### 7a. CATPLOT - STRIP (default)

#### What is a Strip Plot?

A strip plot is catplot's default style - it plots every individual data point as a dot, positioned along the category on one axis and its numeric value on the other. It's essentially a scatter plot adapted for categorical data.

**When to use it:** Use it when you want to see the full spread of individual data points within each category, especially useful for spotting clusters, gaps, or outliers that a summary chart (like a bar chart) would hide.

**Real-life example:** Seeing the actual spread of order values for each sales channel, rather than just their average.

#### Example (Adidas US Sales Dataset)

Question: How is total Sales spread out across each Sales Method?

```python
g = sns.catplot(data=adf, x='Sales Method', y='total',height=6, aspect=1.3)
plt.show()
```

<figure><img src="../../.gitbook/assets/25_catplot_strip_simple.png" alt=""><figcaption></figcaption></figure>

#### Example with Dataset (Adidas US Sales Dataset)

Question: Does this spread differ by Region as well?

```python
g = sns.catplot(data=adf, x='Sales Method', y='total',hue='Region', dodge=True, aspect=2, height=6)
plt.show()
```

<figure><img src="../../.gitbook/assets/26_catplot_strip_hue.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

Online sales show the widest spread of individual transaction values, including the highest-value transactions overall, while In-store transactions are more tightly clustered toward lower totals. Adding Region as hue with dodge=True shows this pattern holds fairly consistently across all 5 regions, though West and Northeast show slightly more high-value outliers within Online sales.

#### Parameters Explanation

* sns.catplot(data=, x=, y=) -> default kind='strip'; plots every individual point along the category axis
* jitter=True -> default; spreads points out slightly so they don't all stack in one vertical line
* dodge=True -> when hue is used, separates each hue category's points side-by-side instead of overlapping them within the same category

(hue, col, row are common parameters - already explained in the "Common Functions" section above)

### 7b. CATPLOT - SWARM

#### What is a Swarm Plot?

A swarm plot is like a strip plot, but it automatically nudges overlapping points sideways so that NO two dots ever overlap. This gives a clearer picture of exactly how many points exist at a similar value.

**When to use it:** Use it instead of a strip plot when your dataset is small enough that overlapping points would otherwise hide how many values are actually clustered together. For large datasets, prefer strip plot instead - swarm can get very slow and cluttered.

**Real-life example:** Visualizing individual order values for a small batch of daily orders, where you want to see every single data point clearly without any overlap.

#### Example (relplot\_data.csv - small dataset)

Question: How do Order Values compare between Premium and Regular customers, point by point?

Strip (default) for comparison first:

```python
rdf = pd.read_csv('relplot_data.csv')

g = sns.catplot(data=rdf, x='Customer_Type', y='Order_Value_K',height=6, aspect=1.3)
plt.show()
```

<figure><img src="../../.gitbook/assets/27_catplot_swarm_strip_compare.png" alt=""><figcaption></figcaption></figure>

Now the same data as a swarm plot:

```python
g = sns.catplot(data=rdf, x='Customer_Type', y='Order_Value_K',kind='swarm', height=6, aspect=1.3)
plt.show()
```

<figure><img src="../../.gitbook/assets/28_catplot_swarm.png" alt=""><figcaption></figcaption></figure>

Notice how every dot is now clearly visible with none overlapping - useful here since the dataset only has 17 rows.

#### Conclusion

Premium customers consistently have higher Order Values (roughly 1.0-1.5K) than Regular customers (roughly 0.4-0.7K), with almost no overlap between the two groups. The swarm plot makes this separation especially clear since every single data point is visible without any points hiding behind others.

#### Parameters Explanation

* kind='swarm' -> switches catplot to a non-overlapping dot layout
* size=5 -> controls the size of each dot (useful to shrink dots if they still feel crowded)

Note: If you have a small dataset, swarm plot is good. But for a large dataset, strip plot is better since swarm becomes slow and overcrowded.

(hue, dodge are common parameters - already explained in the "Common Functions" and Strip Plot sections above)

### 7c. CATPLOT - BOX

#### What is a Box Plot (via catplot)?

Same concept as the matplotlib box plot - summarizes a numeric column using Q1, median, Q3, whiskers, and outliers - but here it's built through catplot, which makes it trivial to compare box plots side-by-side across categories using hue/col/row.

**When to use it:** Use it when you want to quickly compare the spread and outliers of a numeric column across MULTIPLE categories at once, which is much harder to do with matplotlib's plain boxplot.

**Real-life example:** Comparing the spread of Units Sold across different Product categories, to see which products have more inconsistent order sizes.

#### Simple Example (Adidas US Sales Dataset)

Question: What's the overall spread of Units Sold?

```python
g = sns.catplot(data=adf, x='Units Sold', kind='box',height=5, aspect=1.6)
plt.show()
```

<figure><img src="../../.gitbook/assets/29_catplot_box_simple.png" alt=""><figcaption></figcaption></figure>

#### Example with Dataset (Adidas US Sales Dataset)

Question: Does the Units Sold spread differ by Product?

```python
g = sns.catplot(data=adf, x='Units Sold', kind='box',col='Product', col_wrap=2, height=4)
plt.show()
```

<figure><img src="../../.gitbook/assets/30_catplot_box_product.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

Men's Street Footwear has the highest median Units Sold (244), followed by Men's Athletic Footwear and Women's Apparel (both around 200), while Men's Apparel (135) and Women's Athletic Footwear (136) have the lowest medians. This tells us footwear categories tend to move in larger order quantities than apparel categories.

#### Parameters Explanation

* kind='box' -> switches catplot to a box-and-whisker summary per category
* fill=False -> draws the box outline only, without a solid fill color (useful when comparing many overlapping boxes with hue)

(col, col\_wrap, hue are common parameters - already explained in the "Common Functions" section above)

### 7d. CATPLOT - BOXEN

#### What is a Boxen Plot?

A boxen plot (also called a "letter-value plot") is a more detailed version of a box plot. Instead of showing just one box (Q1 to Q3), it shows several nested boxes representing finer percentile splits, giving a better picture of the data's shape - especially useful for larger datasets where a simple box plot hides detail in the tails.

**When to use it:** Use it instead of a regular box plot when you have a large dataset (thousands of rows) and want more detail about the distribution's tails and shape, not just the middle 50%.

**Real-life example:** Examining the detailed spread of thousands of Units Sold transactions, where a simple box plot's whiskers would hide interesting structure in the outer ranges.

#### Simple Example (Adidas US Sales Dataset)

Question: What does the detailed spread of Units Sold look like?

```python
g = sns.catplot(data=adf, x='Units Sold', kind='boxen',height=5, aspect=1.6)
plt.show()
```

<figure><img src="../../.gitbook/assets/31_catplot_boxen_simple.png" alt=""><figcaption></figcaption></figure>

#### Example with Dataset (Adidas US Sales Dataset)

Question: Does this detailed spread differ by Sales Method?

```python
g = sns.catplot(data=adf, x='Units Sold', kind='boxen',col='Sales Method', height=4)
plt.show()
```

<figure><img src="../../.gitbook/assets/32_catplot_boxen_salesmethod.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

The nested boxes reveal that Units Sold has a long right tail (a few very large transactions), which a simple box plot would compress into just a handful of outlier dots. Comparing across Sales Methods shows In-store transactions have a noticeably narrower spread than Online and Outlet, suggesting in-store purchases tend to be more consistent in size.

#### Parameters Explanation

* kind='boxen' -> switches catplot to the detailed nested box (letter-value) style

(col, hue are common parameters - already explained in the "Common Functions" section above)

### 7e. CATPLOT - BAR

#### What is a Bar Plot (via catplot)?

Unlike matplotlib's plt.bar() (which needs pre-aggregated values), Seaborn's bar plot automatically summarizes your raw data - by default showing the MEAN of the numeric column for each category, along with error bars showing the confidence interval.

**When to use it:** Use it when you have raw, row-level data (not pre-grouped) and want a quick summary comparison across categories, without manually calling groupby() first.

**Real-life example:** Comparing average order value across different products directly from raw transaction-level data.

#### Simple Example (Adidas US Sales Dataset)

Question: What is the average total Sales per Product?

```python
g = sns.catplot(data=adf, x='Product', y='total', kind='bar',aspect=2, height=5.5) 
plt.setp(ax.get_xticklabels(), rotation=45, ha='right')
plt.show()
```

<figure><img src="../../.gitbook/assets/33_catplot_bar_simple.png" alt=""><figcaption></figcaption></figure>

#### Example with Dataset (Adidas US Sales Dataset)

Question: What is the TOTAL (not average) Sales per Product, split by Region, without error bars cluttering the chart?

```python
g = sns.catplot(data=adf, x='Product', y='total', kind='bar',aspect=2, height=5.5, estimator='sum', hue='Region', errorbar=None) 
plt.setp(ax.get_xticklabels(), rotation=45, ha='right')
plt.show()
```

<figure><img src="../../.gitbook/assets/34_catplot_bar_sum_region.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

Men's Street Footwear generates the highest total sales overall (\~27.7M), followed by Women's Apparel (\~23.9M) and Men's Athletic Footwear (\~20.6M). Women's Athletic Footwear brings in the least (\~14.3M). Breaking this down by Region (with error bars removed for a cleaner look) shows the ranking stays broadly similar across most regions, meaning Men's Street Footwear is a consistently strong seller everywhere, not just overall.

#### Parameters Explanation

* `kind='bar'` -> switches catplot to a summary bar chart (auto-aggregates raw data)
* `ax.get_xticklabels()` -> gets all the text label objects currently on the x-axis (e.g. "Men's Apparel", "Women's Apparel"...)
* `plt.setp(...)` -> "set properties" - applies formatting to a whole collection of objects at once
* `rotation=45`  -> tilts each label 45 degrees, so long product names don't overlap each other
* `ha='right'`  -> horizontal alignment - anchors the rotated text at its right edge, which keeps tilted labels lined up neatly under their bar instead of drifting sideways

(estimator, errorbar, hue are common parameters - already explained in the "Common Functions" section above)

### 7f. CATPLOT - VIOLIN

#### What is a Violin Plot?

A violin plot combines a box plot with a KDE (smooth density curve), mirrored on both sides to form a "violin" shape. The width at any point shows how common that value is - wider means more data points sit around that value.

**When to use it:** Use it when you want both the summary statistics of a box plot AND the full shape of the distribution (like a KDE) in a single chart - useful for spotting multiple "bumps" (peaks) that a plain box plot would completely hide.

**Real-life example:** Comparing the full shape of Units Sold across different sales channels, to see not just the median but whether sales cluster into distinct "small order" and "large order" groups.

#### Example (Adidas US Sales Dataset)

Question: What is the full shape of the Units Sold distribution?

```python
g = sns.catplot(data=adf, x='Units Sold', kind='violin',fill=False, height=5, aspect=1.6)
plt.show()
```

<figure><img src="../../.gitbook/assets/35_catplot_violin_simple.png" alt=""><figcaption></figcaption></figure>

#### Example with Dataset (Adidas US Sales Dataset)

Question: Does this shape differ across Sales Methods?

```python
g = sns.catplot(data=adf, x='Sales Method', y='Units Sold',kind='violin', height=5.5, aspect=1.5)
plt.show()
```

<figure><img src="../../.gitbook/assets/36_catplot_violin_salesmethod.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

All three sales methods show a similar right-skewed shape - a wide base near low Units Sold values that tapers into a long, thin tail toward higher values. Online's violin is visibly wider/taller near the lower end than In-store's, meaning the bulk of Online orders cluster even more tightly around small quantities before the tail of larger orders kicks in.

#### Parameters Explanation

* kind='violin' -> switches catplot to the violin (box + density) style
* fill=False -> draws the violin outline only, without a solid fill color

(hue is a common parameter - already explained in the "Common Functions" section above)

### 7g. CATPLOT - POINT

#### What is a Point Plot?

A point plot shows one summary value (like the mean) per category as a single dot, with all the dots connected by a line. It's similar to a bar plot, but easier to read when comparing trends or differences across several categories at a glance, since it removes the visual weight of bar height.

**When to use it:** Use it when you want a clean visual comparison of summary values (like averages) across categories, especially when comparing multiple hue groups at once - point plots stay readable where grouped bar charts can get cluttered.

**Real-life example:** Comparing the average sales value across different regions, or comparing the average customer rating across different delivery time brackets.

#### Example (Adidas US Sales Dataset)

Question: What is the average total Sales per Region?

```python
g = sns.catplot(data=adf, x='Region', y='total', kind='point',height=5.5, aspect=1.5)
plt.show()
```

<figure><img src="../../.gitbook/assets/37_catplot_point_simple.png" alt=""><figcaption></figcaption></figure>

#### Example with Dataset (Adidas US Sales Dataset)

Question: What is the TOTAL (not average) Sales per Region?

```python
g = sns.catplot(data=adf, x='Region', y='total', kind='point',estimator='sum', height=5.5, aspect=1.5)
plt.show()
```

<figure><img src="../../.gitbook/assets/38_catplot_point_sum.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

West leads with the highest total sales (\~36.4M), followed by Northeast (\~25.1M), Southeast (\~21.4M), and South (\~20.6M), while Midwest trails behind with the lowest total (\~16.7M). The point plot's connected line makes this ranking easy to scan at a glance compared to reading individual bar heights.

#### Parameters Explanation

* kind='point' -> switches catplot to a single summary point per category, connected by a line
* linestyles='--' -> controls the style of the line connecting the points

(estimator, hue are common parameters - already explained in the "Common Functions" section above)

### 7h. CATPLOT - COUNT

#### What is a Count Plot?

A count plot shows how many rows fall into each category - it's essentially a bar chart of frequencies, similar to a matplotlib histogram but for categorical (not numeric) data. You don't need to provide a y column at all; Seaborn counts the rows for you.

**When to use it:** Use it when you simply want to know "how many of each category do I have" - like counting how many orders went through each sales method, without needing any other numeric column.

**Real-life example:** Counting how many transactions happened through each sales channel (Online, Outlet, In-store) to see which channel is used most often.

#### Example (Adidas US Sales Dataset)

Question: How many transactions happened through each Sales Method?

```python
g = sns.catplot(data=adf, x='Sales Method', kind='count',height=5.5, aspect=1.4)
plt.show()
```

<figure><img src="../../.gitbook/assets/39_catplot_count_simple.png" alt=""><figcaption></figcaption></figure>

#### Example with Dataset (Adidas US Sales Dataset)

Question: Does this split by Sales Method differ per Retailer and Region?

```python
g = sns.catplot(data=adf, x='Sales Method', kind='count',hue='Region', col='Retailer', col_wrap=2, height=4)
plt.show()
```

<figure><img src="../../.gitbook/assets/40_catplot_count_retailer.png" alt=""><figcaption></figcaption></figure>

#### Conclusion

Online is by far the most common sales method (4,889 transactions), followed by Outlet (3,019) and In-store (1,740) - meaning more than half of all Adidas transactions in this dataset happen online. Breaking this down by Retailer and Region shows the same general ranking (Online > Outlet > In-store) holds across most retailer-region combinations, confirming this is a consistent company-wide pattern rather than being driven by just one retailer.

#### Parameters Explanation

* kind='count' -> switches catplot to counting rows per category (no y column needed)

(hue, col, col\_wrap are common parameters - already explained in the "Common Functions" section above)

## Assignments

#### &#x20;Section 1: Relplot – Scatter  - relplot data

1. Create a scatter plot between **Delivery\_Time\_Min** and **Customer\_Rating** using `relplot`.
2. Add **Customer\_Type** as `hue` in the scatter plot.
3. Change the color palette to differentiate Premium and Regular customers.
4. Map **Order\_Value\_K** to the `size` parameter.
5. Set the point size range to `(40, 180)`.
6. Add `style='Customer_Type'` to use different markers.
7. Create separate plots for **Weekday** and **Weekend** using `col`.
8. Create separate plots for different **Weather** conditions using `row`.
9. Filter the dataset to show only **Delhi** orders and plot the scatter.
10. Plot only **Premium customers** and visualize delivery time vs rating.
11. Remove the legend from the scatter plot.
12. Increase plot height and aspect ratio.
13. Create separate scatter plots for each **City** using `col`.
14. Change marker transparency using `alpha`.
15. Sort the data by **Delivery\_Time\_Min** before plotting.

***

#### Section 2: Relplot – Line  - Adidas

16. Create a line plot showing **average Total Sales over Date**.
17. Change the estimator to show **sum of Total Sales**.
18. Plot **Year-wise Total Sales trend**.
19. Add **Region** as `hue` to compare sales trends.
20. Add markers to the line plot.
21. Rotate x-axis labels to avoid overlap.
22. Create separate line plots for **In-store** and **Outlet** sales using `col`.
23. Plot **Product-wise sales trend** over time.
24. Change line styles for different regions.
25. Disable error bars in the line plot.
26. Filter and plot sales data for **2020 only**.
27. Plot **Units Sold** trend over time.
28. Create a line plot for **New York** city sales only.
29. Compare **Men’s vs Women’s products** using `hue`.
30. Increase line thickness for better visibility.

***

#### Section 3: Correlation Heatmap (Sleep / Health Dataset)

31. Select **Sleep Duration, Quality of Sleep, Stress Level, and Age** columns.
32. Compute the correlation matrix for the selected columns.
33. Create a correlation heatmap using Seaborn.
34. Display correlation values inside the heatmap.
35. Change the heatmap color map for strong contrast.
36. Increase the figure size to `(8,6)`.
37. Mask the upper triangle of the heatmap.
38. Center the color scale at zero.
39. Remove the color bar from the heatmap.
40. Rotate x-axis labels for better readability.

***

#### Section 4: Regression – lmplot  - Adidas

41. Create a regression plot between **Units Sold** and **Total Sales**.
42. Add **Product** as `hue` in the regression plot.
43. Disable the confidence interval.
44. Create separate regression plots for each **Region** using `col`.
45. Plot regression only for **In-store** sales.
46. Plot regression only for **Outlet** sales.
47. Change height and aspect ratio of the regression plot.
48. Create a regression plot for **Men’s products only**.
49. Create a regression plot for **Women’s products only**.
50. Compare regression lines for different **Regions** in a single plot.
