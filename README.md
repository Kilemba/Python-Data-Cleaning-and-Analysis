# Python-Data-Cleaning-and-Analysis
A comprehensive guide to data cleaning and analysis techniques using Pandas - covering missing data handling, duplicates removal, data type conversions, grouping, aggregation, and DataFrame operations.

---

## Table of Contents

- [Handling Missing Data](#1-handling-missing-data-isnull-fillna-dropna)
- [Handling Duplicates](#2-handling-duplicates-duplicated-drop_duplicates)
- [Changing Datatypes](#3-changing-datatypes-in-pandas)
- [Grouping and Aggregating](#4-grouping-and-aggregating-with-pandas)
- [Concatenating DataFrames](#5-concatenating-dataframes)
- [Merging DataFrames](#6-merging-dataframes)
- [Joining DataFrames](#7-joining-dataframes)

---

## 1. Handling Missing Data: isnull(), fillna(), dropna()

In pandas, missing values are represented as NaN (Not a Number). Detecting and handling missing values is critical for maintaining data accuracy because many analysis and machine learning algorithms cannot work with missing values. You can identify missing entries using `isnull()`, which returns a Boolean mask showing True for missing values. Summing over this mask gives the count of missing values per column.

Once missing values are detected, you can either fill them using `fillna()` or remove them using `dropna()`. Filling can be done with zeros, the column mean, median, mode, or even interpolated values. Dropping rows or columns is used when missing data is minimal or irrelevant.

### Examples

```python
# Count missing values
df.isnull().sum()
```

```python
# Replace all NaN values with 0
df_filled = df.fillna(0)
```

```python
# Fill NaN in a single column with the mean
df["Value"] = df["Value"].fillna(df["Value"].mean())
```

```python
# Drop rows with any missing value
df_clean = df.dropna()
```

```python
# Drop rows only if ALL columns are missing
df_clean2 = df.dropna(how="all")
```

### More Advanced Example: Fill Some Columns, Drop Others

```python
df["Value"] = df["Value"].fillna(df["Value"].median())  # Fill numeric field
df = df.dropna(subset=["Region"])  # Remove rows missing a region name
```

---

## 2. Handling Duplicates: duplicated(), drop_duplicates()

Duplicates can appear when data is combined from multiple sources, collected repeatedly, or improperly merged. Pandas provides easy ways to detect duplicates using `duplicated()`, which returns a Boolean mask, and you can view these rows by filtering the DataFrame using this mask. To remove duplicates entirely, use `drop_duplicates()`, which keeps the first appearance by default.

### Examples

```python
# Count duplicate rows
df.duplicated().sum()
```

```python
# Display duplicate rows
df[df.duplicated()]
```

```python
# Remove duplicates
df_no_dupes = df.drop_duplicates()
```

### More Advanced Example: Drop Duplicates Based on Specific Columns

```python
# Remove duplicates only if both Region and Year are the same
df_unique = df.drop_duplicates(subset=["Region", "Year"])
```

---

## 3. Changing Datatypes in Pandas

In data analysis, every column must have the correct datatype—numbers should be numeric, dates should be datetime, and categories should be strings. If datatypes are wrong, calculations may fail or give incorrect results. Pandas provides simple tools to convert datatypes.

### a. Changing a Single Column Type with astype()

The `astype()` method is the most common way to convert a column from one type to another. For example, you can convert integers to floats, strings to integers, or even to category types.

```python
df['Age'] = df['Age'].astype(float)
```

After doing this, Pandas updates the column and shows the new datatype when you run `df.dtypes`.

### b. Converting Strings to DateTime using pd.to_datetime()

Sometimes a column stores date values as plain text (strings), which prevents Pandas from performing date operations such as sorting by date or calculating time differences.

To fix this, use:

```python
df['Join Date'] = pd.to_datetime(df['Join Date'])
```

This converts the entire column into a proper datetime format.

### c. Changing Multiple Columns at Once

If many columns need datatype changes, you can pass a dictionary where keys are column names and values are the desired types:

```python
df = df.astype({'Age': float, 'Salary': int})
```

This is cleaner and more efficient than converting each column one by one.

---

## 4. Grouping and Aggregating with Pandas

When working with large tables, it's important to summarize the data—for example, getting totals, averages, or counts. Pandas provides powerful tools such as `groupby()` and `agg()` to help analyze data efficiently.

### a. Understanding Aggregation

Aggregation means applying a function that reduces many values to one value.

**For example:**
- `sum()` → adds all values
- `mean()` → calculates average
- `min()` → finds the smallest value
- `max()` → finds the largest value
- `count()` → counts number of rows
- `std()` → calculates standard deviation
- `describe()` → gives a summary of key statistics

```python
df.sum()
```

```python
df.describe()
```

```python
df.agg(['sum', 'min', 'max'])
```

### b. Grouping Data (groupby() Method)

Grouping means breaking your dataset into chunks based on a column and then performing calculations for each group.

It follows three steps:
1. Split the data into groups
2. Apply a function (sum, mean, count, etc.)
3. Combine results into a new table

#### Example: Group by Single Column

```python
df.groupby('Item')['Price'].sum()
```

This will show total earnings for each item.

#### Group by Multiple Columns

```python
df.groupby(['Item', 'Flavor'])['Price'].sum()
```

This creates detailed summaries, such as total earnings for each flavor of each item.

---

## 5. Concatenating DataFrames

Concatenation means joining DataFrames either:
- **Vertically** → stacking them on top of each other
- **Horizontally** → placing them side by side

### a. Vertical Concatenation with pd.concat()

```python
res = pd.concat([df, df1])
```

This stacks the rows of `df1` beneath `df`.

### b. Choosing How Columns Should Align (Join Logic)

When concatenating horizontally:
- `join='inner'` → keeps only common columns
- `join='outer'` → keeps all columns

```python
pd.concat([df, df1], axis=1, join='inner')
```

```python
pd.concat([df, df1], axis=1, join='outer')
```

### c. Concatenating While Ignoring the Original Index

If you want a fresh index:

```python
pd.concat([df, df1], ignore_index=True)
```

### d. Adding Keys When Concatenating

Keys create a hierarchical index that indicates which DataFrame each row came from.

```python
pd.concat([df, df1], keys=['Group1', 'Group2'])
```

### e. Concatenating Mixed Objects (DataFrame + Series)

You can combine a DataFrame with a Series:

```python
pd.concat([df, s1], axis=1)
```

Pandas automatically aligns data based on index values.

---

## 6. Merging DataFrames

Merging is similar to SQL joins. It combines DataFrames based on matching column values.

### a. Merge Using One Common Column

```python
pd.merge(df, df1, on='key')
```

Only rows with matching keys are combined.

### b. Merge Using Multiple Columns

```python
pd.merge(df, df1, on=['key', 'key1'])
```

Both keys must match for rows to merge.

### c. Merge Types (how Argument)

| Merge Type | SQL Equivalent | Meaning |
|------------|----------------|---------|
| `left` | LEFT JOIN | Keep all rows from left DataFrame |
| `right` | RIGHT JOIN | Keep all rows from right DataFrame |
| `outer` | FULL JOIN | Keep all rows from both DataFrames |
| `inner` | INNER JOIN | Keep only rows that match in both |

### Examples

```python
pd.merge(df, df1, how='left', on=['key','key1'])
```

```python
pd.merge(df, df1, how='right', on=['key','key1'])
```

```python
pd.merge(df, df1, how='outer', on=['key','key1'])
```

```python
pd.merge(df, df1, how='inner', on=['key','key1'])
```

---

## 7. Joining DataFrames

`.join()` is used when you want to combine DataFrames based on their index instead of a specific column. It is simpler than `merge()` when indexes already line up.

### a. Basic Join

```python
df.join(df1)
```

This joins columns of `df1` to `df` using their indexes.

### b. Outer Join with join()

```python
df.join(df1, how='outer')
```

This keeps all indexes from both DataFrames and fills missing values with NaN.

---

## Best Practices

- Always check for missing values before analysis using `df.isnull().sum()`
- Verify data types with `df.dtypes` before performing calculations
- Use `df.info()` to get a quick overview of your DataFrame structure
- Document your cleaning steps for reproducibility
- Keep a copy of the original data before making transformations

---

## Contributing

Feel free to contribute to this guide by submitting pull requests or opening issues for suggestions and improvements.

---

## License

This guide is provided as-is for educational purposes.
