# Pandas Examples - explained for beginners

Part 1 (examples 1-25) covers the beginner essentials; part 2 (26-40) goes
intermediate. Each section has a short explanation, then a code cell you can run.

**How to read the notes:**
- **What it does** explains the goal of the example in plain words.
- **Notes** point out details that usually confuse beginners.
- **Try it** suggests a small change so you can experiment.

Run cells top to bottom (or click **Run All**).

## 0. Import

**What it does:** loads pandas and gives it the conventional nickname `pd`.

**Notes:**
- pandas is built on top of NumPy - a DataFrame is essentially labeled NumPy columns.
- `pd.` is the standard prefix you will see in almost all pandas code.


```python
# 0. Import
import pandas as pd
print('pandas version:', pd.__version__)
```

    pandas version: 3.1.2
    

## 1. Series - the 1-D building block

**What it does:** creates a `Series` - a 1-D array *with labels* (an index).

**Notes:**
- Unlike a NumPy array, every value has a label. Without labels, pandas numbers them 0, 1, 2...
- You can give your own labels with `index=`.
- Arithmetic works element-wise, aligned by label (see example 6 of NumPy for the idea).

**Try it:** make `pd.Series([10, 20, 30], index=['a', 'b', 'c'])` and print `s['b']`.


```python
s = pd.Series([10, 20, 30, 40])
print(s)
print()
print('values :', s.values)
print('index  :', s.index.tolist())
print('mean   :', s.mean())
```

    0    10
    1    20
    2    30
    3    40
    dtype: int64
    
    values : [10 20 30 40]
    index  : [0, 1, 2, 3]
    mean   : 25.0
    

## 2. DataFrame from a dict

**What it does:** builds a `DataFrame` - pandas' 2-D table - from a dictionary.

**Notes:**
- Each dict key becomes a *column name*, each list becomes that column's values.
- All lists must have the same length.
- This is the most common way to create small tables by hand.

**Try it:** add a third column, e.g. `'city': ['Delhi', 'Mumbai', 'Pune']`.


```python
df = pd.DataFrame({
    'name': ['Ann', 'Bob', 'Cid'],
    'age': [25, 30, 35],
    'score': [88.5, 92.0, 75.5],
})
print(df)
```

      name  age  score
    0  Ann   25   88.5
    1  Bob   30   92.0
    2  Cid   35   75.5
    

## 3. DataFrame from records

**What it does:** builds a DataFrame from a list of dictionaries (one per row).

**Notes:**
- Each dict is one *row*; keys that are missing in some rows become NaN.
- This is the shape JSON APIs usually return - very common when working with real data.
- You can set a column as the index with `set_index` (see example 18).

**Try it:** add `{'name': 'Dan', 'age': 28}` (no score) and see what appears in the score column.


```python
records = [
    {'name': 'Ann', 'age': 25, 'score': 88.5},
    {'name': 'Bob', 'age': 30, 'score': 92.0},
    {'name': 'Cid', 'age': 35, 'score': 75.5},
]
df = pd.DataFrame(records)
print(df)
```

      name  age  score
    0  Ann   25   88.5
    1  Bob   30   92.0
    2  Cid   35   75.5
    

## 4. First and last rows: head / tail

**What it does:** peeks at the first or last rows of a big table.

**Notes:**
- `head()` shows 5 rows by default; pass a number to change it.
- Essential with real datasets that have thousands of rows - never print the whole thing.
- `df` alone prints *everything* (capped by pandas display options).

**Try it:** try `df.head(2)` and `df.tail(1)`.


```python
df = pd.DataFrame({'x': range(10), 'y': range(100, 110)})
print('head:')
print(df.head())
print('tail(3):')
print(df.tail(3))
```

    head:
       x    y
    0  0  100
    1  1  101
    2  2  102
    3  3  103
    4  4  104
    tail(3):
       x    y
    7  7  107
    8  8  108
    9  9  109
    

## 5. Inspecting a DataFrame

**What it does:** shows the basic metadata of a table.

**Notes:**
- `shape` = (rows, columns) as a tuple.
- `columns` lists the column names; `dtypes` lists the type of each column.
- `info()` prints a compact summary: column names, non-null counts, dtypes, memory usage. It is a *print*, not a return value.

**Try it:** call `df.info()` on the record DataFrame from example 3 - notice the missing value there counts as fewer non-null entries.


```python
df = pd.DataFrame({'name': ['Ann', 'Bob'], 'age': [25, 30], 'score': [88.5, 92.0]})
print('shape  :', df.shape)
print('columns:', df.columns.tolist())
print('dtypes :')
print(df.dtypes)
df.info()
```

    shape  : (2, 3)
    columns: ['name', 'age', 'score']
    dtypes :
    name         str
    age        int64
    score    float64
    dtype: object
    <class 'pandas.DataFrame'>
    RangeIndex: 2 entries, 0 to 1
    Data columns (total 3 columns):
     #   Column  Non-Null Count  Dtype  
    ---  ------  --------------  -----  
     0   name    2 non-null      str    
     1   age     2 non-null      int64  
     2   score   2 non-null      float64
    dtypes: float64(1), int64(1), str(1)
    memory usage: 180.0 bytes
    

## 6. describe - quick statistics

**What it does:** summarizes numeric columns: count, mean, std, min, quartiles, max.

**Notes:**
- Only numeric columns are included by default; text columns are ignored.
- `describe(include='all')` also summarizes object/text columns (with different stats).
- A quick first look before any cleaning - count reveals missing values immediately.

**Try it:** run `df.describe(include='all')` on a table with text columns.


```python
df = pd.DataFrame({
    'age': [25, 30, 35, 40],
    'score': [88.5, 92.0, 75.5, 60.0],
})
print(df.describe())
```

                 age      score
    count   4.000000   4.000000
    mean   32.500000  79.000000
    std     6.454972  14.520101
    min    25.000000  60.000000
    25%    28.750000  71.625000
    50%    32.500000  82.000000
    75%    36.250000  89.375000
    max    40.000000  92.000000
    

## 7. Selecting columns

**What it does:** shows the difference between selecting one column and several.

**Notes:**
- `df['age']` returns a **Series** (1-D).
- `df[['age', 'score']]` - note the double brackets - returns a **DataFrame** (2-D).
- This Series/DataFrame distinction is the number 1 source of confusion for beginners.

**Try it:** print `type(df['age'])` and `type(df[['age']])`.


```python
df = pd.DataFrame({'age': [25, 30], 'score': [88.5, 92.0], 'city': ['Delhi', 'Pune']})
print('one column (Series):')
print(df['age'])
print('several columns (DataFrame):')
print(df[['age', 'score']])
```

    one column (Series):
    0    25
    1    30
    Name: age, dtype: int64
    several columns (DataFrame):
       age  score
    0   25   88.5
    1   30   92.0
    

## 8. iloc - selection by position

**What it does:** selects rows/columns by their *integer position*, like NumPy.

**Notes:**
- `df.iloc[row, column]` - both are positions starting at 0.
- `df.iloc[0]` = first row (all columns); `df.iloc[:2, 0]` = first two rows of the first column.
- `:` means "everything", exactly like in NumPy slicing.

**Try it:** print `df.iloc[-1]` (the last row).


```python
df = pd.DataFrame({'name': ['Ann', 'Bob', 'Cid'], 'age': [25, 30, 35]})
print(df.iloc[0])
print()
print(df.iloc[0, 1])
print()
print(df.iloc[:2, 0])
```

    name    Ann
    age      25
    Name: 0, dtype: object
    
    25
    
    0    Ann
    1    Bob
    Name: name, dtype: str
    

## 9. loc - selection by label

**What it does:** selects rows/columns by their *label* (index name or column name).

**Notes:**
- `df.loc['y']` selects the row whose index label is `'y'`.
- Slicing with loc is **inclusive** of the end label (`'x':'y'` includes `'y'`) - different from Python lists!
- In pandas 3, square brackets like `df[0]` are label-based too; use `iloc` when you mean position.

**Try it:** compare `df.loc['x':'y']` with `df.iloc[0:1]` - one includes two rows, the other only one.


```python
df = pd.DataFrame(
    {'name': ['Ann', 'Bob', 'Cid'], 'age': [25, 30, 35]},
    index=['x', 'y', 'z'],
)
print(df.loc['y'])
print()
print(df.loc['y', 'age'])
print()
print(df.loc['x':'y', 'name'])
```

    name    Bob
    age      30
    Name: y, dtype: object
    
    30
    
    x    Ann
    y    Bob
    Name: name, dtype: str
    

## 10. Filtering rows with a condition

**What it does:** keeps only the rows that satisfy a boolean condition.

**Notes:**
- `df['age'] > 28` creates a True/False Series - one per row.
- Putting it in brackets keeps the True rows (same idea as NumPy masking).
- The index of the result keeps the original row labels (note the gaps: 1, 2 - not 0, 1).

**Try it:** filter on the score column instead.


```python
df = pd.DataFrame({'name': ['Ann', 'Bob', 'Cid'], 'age': [25, 30, 35]})
mask = df['age'] > 28
print('mask:')
print(mask)
print('filtered:')
print(df[mask])
```

    mask:
    0    False
    1     True
    2     True
    Name: age, dtype: bool
    filtered:
      name  age
    1  Bob   30
    2  Cid   35
    

## 11. Combining conditions

**What it does:** filters with two conditions at once.

**Notes:**
- Use `&` (and), `|` (or), `~` (not) - NOT the words `and`/`or`.
- Wrap each condition in parentheses: `(a) & (b)` - without them Python evaluates it wrongly.
- `between(low, high)` is a handy shortcut for two comparisons on the same column.

**Try it:** keep rows where age is under 30 OR the score is above 90.


```python
df = pd.DataFrame({'age': [25, 30, 35, 40], 'score': [88.5, 92.0, 75.5, 60.0]})
print(df[(df['age'] > 26) & (df['score'] > 80)])
print()
print(df[df['age'].between(30, 40)])
```

       age  score
    1   30   92.0
    
       age  score
    1   30   92.0
    2   35   75.5
    3   40   60.0
    

## 12. isin - matching a list of values

**What it does:** keeps rows whose column value is in a given list.

**Notes:**
- `df['city'].isin(['Delhi', 'Pune'])` is much cleaner than chaining `==` with `|`.
- Also used to check a value is among some allowed set.

**Try it:** negate it with `~` to *exclude* those cities.


```python
df = pd.DataFrame({'city': ['Delhi', 'Mumbai', 'Pune', 'Mumbai'], 'score': [1, 2, 3, 4]})
print(df[df['city'].isin(['Delhi', 'Pune'])])
```

        city  score
    0  Delhi      1
    2   Pune      3
    

## 13. Adding a new column

**What it does:** creates a new column from an expression or a scalar.

**Notes:**
- `df['double'] = df['score'] * 2` computes element-wise and stores the result.
- Assigning a single value (`'pass'`) fills the whole column with it.
- The length must match the number of rows.

**Try it:** add a `'grade'` column using `df['score'].apply(...)` (see example 31 for apply).


```python
df = pd.DataFrame({'score': [88.5, 92.0, 75.5]})
df['double'] = df['score'] * 2
df['status'] = 'ok'
print(df)
```

       score  double status
    0   88.5   177.0     ok
    1   92.0   184.0     ok
    2   75.5   151.0     ok
    

## 14. Modifying a column

**What it does:** updates values in an existing column.

**Notes:**
- Assigning to `df['col']` replaces the whole column.
- Assigning with a mask (`df.loc[mask, 'col'] = ...`) changes only selected rows - the safe, explicit way.
- Avoid `inplace=True` in modern pandas; plain assignment is clearer.

**Try it:** raise the score by 5 for everyone with age over 26.


```python
df = pd.DataFrame({'name': ['Ann', 'Bob'], 'score': [88.5, 92.0]})
df['score'] = df['score'].round(0).astype(int)
df.loc[df['name'] == 'Ann', 'score'] = 0
print(df)
```

      name  score
    0  Ann      0
    1  Bob     92
    

## 15. Dropping columns and rows

**What it does:** removes columns or rows from a table.

**Notes:**
- `drop(columns=['col'])` removes columns; `drop(index=[...])` removes rows.
- By default `drop` returns a *new* DataFrame - the original stays untouched unless you reassign.
- `axis=1` is the older way of saying "columns" (`axis=0` = rows).

**Try it:** drop row 0 as well with `df.drop(index=[0])`.


```python
df = pd.DataFrame({'a': [1, 2], 'b': [3, 4], 'c': [5, 6]})
print(df.drop(columns=['b']))
print()
print(df.drop(columns=['b'], ).drop(index=[0]))
```

       a  c
    0  1  5
    1  2  6
    
       a  c
    1  2  6
    

## 16. Sorting rows: sort_values

**What it does:** orders rows by one or more column values.

**Notes:**
- Default is ascending; `ascending=False` reverses it.
- `by` can be a list to sort by several columns (first one wins, then the next).
- `na_position='first'` decides where missing values go.
- Sorting keeps each row's index label attached to its row.

**Try it:** sort by score, then by age with `by=['age', 'score']`.


```python
df = pd.DataFrame({'name': ['Ann', 'Bob', 'Cid'], 'age': [35, 25, 30], 'score': [75.5, 88.5, 92.0]})
print(df.sort_values(by='age'))
print()
print(df.sort_values(by='score', ascending=False))
```

      name  age  score
    1  Bob   25   88.5
    2  Cid   30   92.0
    0  Ann   35   75.5
    
      name  age  score
    2  Cid   30   92.0
    1  Bob   25   88.5
    0  Ann   35   75.5
    

## 17. Sorting by index: sort_index

**What it does:** orders rows by their index labels instead of values.

**Notes:**
- Useful after filtering or concatenating, when row labels get out of order.
- `sort_index(ascending=False)` for descending.

**Try it:** after `df.sort_values('age')`, the index is scrambled - run `sort_index()` on it to restore order.


```python
df = pd.DataFrame({'age': [35, 25, 30]}, index=['c', 'a', 'b'])
print(df.sort_index())
```

       age
    a   25
    b   30
    c   35
    

## 18. Renaming columns

**What it does:** renames columns (or index labels).

**Notes:**
- Pass a mapping `{'old': 'new'}`; columns not mentioned stay the same.
- `columns=lambda c: c.upper()` transforms every name with a function.
- Returns a new DataFrame unless reassigned.

**Try it:** rename `'age'` to `'Age (years)'`.


```python
df = pd.DataFrame({'name': ['Ann'], 'age': [25], 'score': [88.5]})
print(df.rename(columns={'age': 'Age (years)'}))
print()
print(df.rename(columns=str.upper))
```

      name  Age (years)  score
    0  Ann           25   88.5
    
      NAME  AGE  SCORE
    0  Ann   25   88.5
    

## 19. Counting values: value_counts

**What it does:** counts how many times each distinct value appears in a column.

**Notes:**
- Result is sorted from most to least frequent.
- `normalize=True` gives proportions instead of counts.
- One of the most-used functions for exploring categorical data.

**Try it:** add `normalize=True` to see percentages.


```python
s = pd.Series(['Delhi', 'Mumbai', 'Delhi', 'Pune', 'Delhi', 'Mumbai'])
print(s.value_counts())
print()
print(s.value_counts(normalize=True).round(2))
```

    Delhi     3
    Mumbai    2
    Pune      1
    Name: count, dtype: int64
    
    Delhi     0.50
    Mumbai    0.33
    Pune      0.17
    Name: proportion, dtype: float64
    

## 20. Unique values: unique / nunique

**What it does:** lists or counts the distinct values in a column.

**Notes:**
- `unique()` returns a NumPy array of distinct values (in order of appearance).
- `nunique()` just counts them - handy for checking how many categories exist.
- `nunique()` also counts NaN as a value by default; pass `dropna=False` to keep it (default in pandas 3 is dropna=True).

**Try it:** try `s.nunique()` versus `s.nunique(dropna=False)`.


```python
s = pd.Series(['Delhi', 'Mumbai', 'Delhi', None, 'Pune'])
print('unique :', s.unique())
print('nunique:', s.nunique())
```

    unique : <StringArray>
    ['Delhi', 'Mumbai', nan, 'Pune']
    Length: 4, dtype: str
    nunique: 3
    

## 21. Detecting missing values

**What it does:** finds where the table has missing data (NaN/None/NaT).

**Notes:**
- `isna()` (alias `isnull()`) returns True/False per cell.
- Chaining `.sum()` counts missing per column - usually what you actually want.
- `df.isna().any()` tells which columns contain at least one missing value.

**Try it:** try `df.isna().sum(axis=1)` to count missing values per row.


```python
df = pd.DataFrame({'a': [1.0, None, 3.0], 'b': ['x', 'y', None]})
print(df.isna())
print()
print(df.isna().sum())
```

           a      b
    0  False  False
    1   True  False
    2  False   True
    
    a    1
    b    1
    dtype: int64
    

## 22. Removing missing data: dropna

**What it does:** removes rows (or columns) that contain missing values.

**Notes:**
- Default: a row is dropped if *any* value in it is missing.
- `how='all'` only drops rows where *everything* is missing.
- `subset=['col']` only checks the given columns.
- Dropping is one option - filling (next example) is often better, because dropping loses data.

**Try it:** compare `df.dropna()` with `df.dropna(how='all')`.


```python
df = pd.DataFrame({'a': [1.0, None, 3.0, None], 'b': [None, 'y', 'z', None]})
print(df)
print()
print(df.dropna())
```

         a    b
    0  1.0  NaN
    1  NaN    y
    2  3.0    z
    3  NaN  NaN
    
         a  b
    2  3.0  z
    

## 23. Filling missing data: fillna

**What it does:** replaces missing values with something meaningful.

**Notes:**
- You can fill with a constant (`0`), or with a statistic like the column mean.
- `method='ffill'` carries the previous value forward (common in time series).
- Filling with the mean is a classic beginner cleaning step - but think before you do it in real analysis.

**Try it:** fill column `'a'` with its mean instead of 0.


```python
df = pd.DataFrame({'a': [1.0, None, 3.0, None]})
print(df.fillna(0))
print()
print(df.fillna(df['a'].mean()))
print()
print(df.ffill())
```

         a
    0  1.0
    1  0.0
    2  3.0
    3  0.0
    
         a
    0  1.0
    1  2.0
    2  3.0
    3  2.0
    
         a
    0  1.0
    1  1.0
    2  3.0
    3  3.0
    

## 24. Converting types: astype

**What it does:** converts a column from one dtype to another.

**Notes:**
- Text columns read from files are often strings even when they look numeric - `astype(int)` fixes that.
- Converting a column with NaN to int fails; use float, or `Int64` (capital I) which allows missing values.
- `pd.to_numeric(df['col'], errors='coerce')` turns unparseable values into NaN instead of crashing.

**Try it:** try `df['score'].astype(int)` before and after the conversion.


```python
df = pd.DataFrame({'id': [1, 2, 3], 'score': ['88', '92', '75']})
print(df.dtypes)
df['score'] = df['score'].astype(int)
print(df.dtypes)
print('mean:', df['score'].mean())
```

    id       int64
    score      str
    dtype: object
    id       int64
    score    int64
    dtype: object
    mean: 85.0
    

## 25. Quick arithmetic and stats per column

**What it does:** runs basic math on columns - the beginner's daily bread.

**Notes:**
- Operations between two columns align by index: `df['a'] + df['b']` adds row by row.
- `mean`, `sum`, `min`, `max`, `std`, `median` work on a whole column (a Series).
- `df.mean(numeric_only=True)` summarizes every numeric column at once.
- `idxmax()` gives the *index* of the maximum - great to find "which row won".

**Try it:** print `df['score'].idxmax()` - which row has the best score?


```python
df = pd.DataFrame({'price': [10, 20, 30], 'qty': [3, 1, 2]})
df['total'] = df['price'] * df['qty']
print(df)
print()
print('mean total  :', df['total'].mean())
print('best row idx:', df['total'].idxmax())
print(df.mean(numeric_only=True))
```

       price  qty  total
    0     10    3     30
    1     20    1     20
    2     30    2     60
    
    mean total  : 36.666666666666664
    

    best row idx: 2
    price    20.000000
    qty       2.000000
    total    36.666667
    dtype: float64
    

# Part 2 - Intermediate examples

Tighter techniques for real work: grouping, joining, reshaping, dates and windows.

## 26. groupby - split, apply, combine

**What it does:** summarizes data per category - "average score per city".

**Notes:**
- Think: split rows into groups, compute something per group, combine into a new table.
- Select the column first (`df.groupby('city')['score']`) to get a Series, or leave it off for a DataFrame.
- `.agg(['mean', 'max', 'count'])` computes several statistics at once.
- The grouping column becomes the new index.

**Try it:** group by `'city'` and aggregate the `'score'` with `'sum'`.


```python
df = pd.DataFrame({
    'city': ['Delhi', 'Mumbai', 'Delhi', 'Pune', 'Mumbai', 'Delhi'],
    'score': [88, 92, 75, 60, 81, 95],
})
print(df.groupby('city')['score'].mean())
print()
print(df.groupby('city')['score'].agg(['mean', 'max', 'count']))
```

    city
    Delhi     86.0
    Mumbai    86.5
    Pune      60.0
    Name: score, dtype: float64
    
            mean  max  count
    city                    
    Delhi   86.0   95      3
    Mumbai  86.5   92      2
    Pune    60.0   60      1
    

## 27. groupby with several columns

**What it does:** groups by a combination of columns - a hierarchical breakdown.

**Notes:**
- `groupby(['region', 'product'])` creates one group per *pair* of values.
- The result has a MultiIndex (two-level index); `reset_index()` flattens it back into columns.
- Add `sort_values` afterwards to rank the combinations.

**Try it:** remove `reset_index()` and look at the index structure.


```python
sales = pd.DataFrame({
    'region': ['North', 'North', 'South', 'South', 'North'],
    'product': ['A', 'B', 'A', 'A', 'A'],
    'amount': [100, 200, 150, 50, 90],
})
result = sales.groupby(['region', 'product'])['amount'].sum().reset_index()
print(result.sort_values('amount', ascending=False))
```

      region product  amount
    1  North       B     200
    2  South       A     200
    0  North       A     190
    

## 28. pivot_table - Excel-style summary

**What it does:** builds a summary grid: one column per category, one row per category, values aggregated.

**Notes:**
- `index` = what goes on rows, `columns` = what goes on columns, `values` = what gets aggregated.
- Default aggregation is `mean`; set `aggfunc` for anything else (`'sum'`, `'count'`, ...).
- Equivalent to a `groupby` reshaped - this is the classic "cross table" from spreadsheets.

**Try it:** add `margins=True` to get row/column totals.


```python
df = pd.DataFrame({
    'team': ['A', 'A', 'B', 'B', 'A', 'B'],
    'player': ['p1', 'p2', 'p3', 'p4', 'p5', 'p6'],
    'points': [10, 20, 15, 25, 30, 5],
})
print(df.pivot_table(index='team', values='points', aggfunc='mean'))
print()
print(df.pivot_table(index='team', columns='player', values='points', aggfunc='sum', fill_value=0))
```

          points
    team        
    A       20.0
    B       15.0
    
    

    player  p1  p2  p3  p4  p5  p6
    team                          
    A       10  20   0   0  30   0
    B        0   0  15  25   0   5
    

## 29. merge - joining tables like SQL

**What it does:** combines two tables on a shared key column.

**Notes:**
- `how='inner'` keeps only matching keys; `'left'` keeps all rows of the left table (missing matches become NaN); `'right'` and `'outer'` are the other variants.
- The key column must exist in both tables (names can differ with `left_on`/`right_on`).
- Verify the row count after merging - duplicate keys multiply rows!

**Try it:** change `how='left'` to `how='inner'` and compare how many rows remain.


```python
employees = pd.DataFrame({
    'emp_id': [1, 2, 3],
    'name': ['Ana', 'Ben', 'Cara'],
    'dept_id': [10, 20, 10],
})
departments = pd.DataFrame({'dept_id': [10, 20, 30], 'dept': ['Engineering', 'Sales', 'HR']})
print(pd.merge(employees, departments, on='dept_id', how='left'))
```

       emp_id  name  dept_id         dept
    0       1   Ana       10  Engineering
    1       2   Ben       20        Sales
    2       3  Cara       10  Engineering
    

## 30. concat - stacking tables

**What it does:** glues DataFrames together (rows by default, columns with `axis=1`).

**Notes:**
- Unlike merge, concat does not match keys - it just stacks.
- `ignore_index=True` renumbers the rows 0..n instead of keeping duplicates of the original labels.
- With `axis=1` it aligns on the index (like a horizontal join).

**Try it:** remove `ignore_index=True` and watch the index repeat itself.


```python
a = pd.DataFrame({'x': [1, 2]})
b = pd.DataFrame({'x': [3, 4]})
print(pd.concat([a, b], ignore_index=True))
print()
print(pd.concat([a, pd.DataFrame({'y': [10, 20]})], axis=1))
```

       x
    0  1
    1  2
    2  3
    3  4
    
       x   y
    0  1  10
    1  2  20
    

## 31. apply - run any function

**What it does:** applies a custom Python function to a Series or to rows of a DataFrame.

**Notes:**
- On a Series: `s.apply(func)` calls `func` on each value.
- On a DataFrame with `axis=1`: `func` receives each row as a Series - you can combine several columns there.
- `axis=0` (default) passes each column instead.
- It is flexible but slow on big data - prefer vectorized operations when possible.

**Try it:** change `axis=1` to `axis=0` and see what the function receives.


```python
df = pd.DataFrame({'name': ['Ann', 'Bob'], 'qty': [2, 5], 'price': [10.0, 4.0]})
df['name_len'] = df['name'].apply(len)
df['total'] = df.apply(lambda row: row['qty'] * row['price'], axis=1)
print(df)
```

      name  qty  price  name_len  total
    0  Ann    2   10.0         3   20.0
    1  Bob    5    4.0         3   20.0
    

## 32. map and replace - transform categories

**What it does:** translates values through a dictionary.

**Notes:**
- `Series.map(mapping)` replaces each value using the dict; unmatched values become NaN (unless using `na_action` tricks).
- `Series.replace(...)` only replaces matches and leaves the rest untouched.
- `map` also accepts a function: `s.map(len)`.

**Try it:** map the `'grade'` column to `{'A': 4, 'B': 3, 'C': 2}`.


```python
s = pd.Series(['dog', 'cat', 'dog', 'bird'])
print('map    :')
print(s.map({'dog': 'woof', 'cat': 'meow'}))
print('replace:')
print(s.replace({'dog': 'woof', 'cat': 'meow'}))
```

    map    :
    0    woof
    1    meow
    2    woof
    3     NaN
    dtype: str
    replace:
    0    woof
    1    meow
    2    woof
    3    bird
    dtype: str
    

## 33. String operations: the .str accessor

**What it does:** runs vectorized text operations on a whole column.

**Notes:**
- `.str` unlocks Python string methods element-wise: `strip`, `lower`, `upper`, `len`, `contains`, `split`, `replace`, ...
- `.str.contains('x')` returns a boolean Series - perfect for filtering.
- Missing values (NaN) propagate as NaN instead of crashing.

**Try it:** filter with `df[df['name'].str.contains('li', case=False)]`.


```python
s = pd.Series([' Alice ', 'BOB', 'charlie', None])
print(s.str.strip().str.capitalize())
print()
print(s.str.len())
print()
print(s.str.contains('b', case=False))
```

    0      Alice
    1        Bob
    2    Charlie
    3        NaN
    dtype: str
    
    0    7.0
    1    3.0
    2    7.0
    3    NaN
    dtype: float64
    
    0    False
    1     True
    2    False
    3    False
    dtype: bool
    

## 34. Dates and times

**What it does:** parses dates and extracts components from them.

**Notes:**
- `pd.to_datetime` converts strings to datetime64.
- The `.dt` accessor exposes `year`, `month`, `day`, `dayofweek` (0 = Monday), `day_name()`, ...
- Date differences give Timedelta objects; arithmetic between dates works naturally.

**Try it:** print `s.dt.day_name()` and `(s.max() - s.min()).days`.


```python
s = pd.to_datetime(pd.Series(['2026-01-15', '2026-02-20', '2026-03-05', '2026-04-18']))
print(s)
print()
print('year    :', s.dt.year.tolist())
print('month   :', s.dt.month.tolist())
print('weekday :', s.dt.dayofweek.tolist())
print('range   :', s.max() - s.min())
```

    0   2026-01-15
    1   2026-02-20
    2   2026-03-05
    3   2026-04-18
    dtype: datetime64[us]
    
    year    : [2026, 2026, 2026, 2026]
    month   : [1, 2, 3, 4]
    weekday : [3, 4, 3, 5]
    range   : 93 days 00:00:00
    

    C:\Users\dell\AppData\Local\Temp\ipykernel_7780\156070251.py:6: Pandas4Warning: Series.dt.dayofweek is deprecated and will be removed in a future version. Use Series.dt.day_of_week instead.
      print('weekday :', s.dt.dayofweek.tolist())
    

## 35. Reading and writing CSV

**What it does:** round-trips a table through a CSV file - the standard interchange format.

**Notes:**
- `to_csv` writes the index to the file by default; `index=False` usually drops it.
- `read_csv` guesses column types - check dtypes after reading (text that looks numeric becomes int/float).
- `read_csv` handles URLs too: `pd.read_csv('https://.../file.csv')` works directly.
- Here we write, read back and delete the file at the end.

**Try it:** open `sample.csv` in an editor *before* it is deleted.


```python
import os
df = pd.DataFrame({'name': ['Ann', 'Bob'], 'age': [25, 30]})
df.to_csv('sample.csv', index=False)
print(open('sample.csv').read())
back = pd.read_csv('sample.csv')
print(back)
print(back.dtypes)
os.remove('sample.csv')
```

    name,age
    Ann,25
    Bob,30
    

    
      name  age
    0  Ann   25
    1  Bob   30
    name      str
    age     int64
    dtype: object
    

## 36. query - SQL-like filtering

**What it does:** filters rows with a readable string expression instead of masks.

**Notes:**
- `df.query("score > 80 and age < 30")` is equivalent to masking with `&`.
- Column names can be used directly; backtick columns with spaces: `` df.query("`my col` > 0") ``.
- Prefix computed variables with `@`: `threshold = 80; df.query("score > @threshold")`.

**Try it:** add a third condition with `or`.


```python
df = pd.DataFrame({'age': [25, 30, 35, 22], 'score': [88, 92, 75, 95]})
print(df.query('score > 80 and age < 30'))
threshold = 90
print(df.query('score > @threshold'))
```

       age  score
    0   25     88
    3   22     95
       age  score
    1   30     92
    3   22     95
    

## 37. rolling - moving statistics

**What it does:** computes statistics over a sliding window - rolling mean, sum, etc.

**Notes:**
- `s.rolling(3).mean()` replaces each value by the mean of it and the 2 before it.
- The first 2 values are NaN because the window is incomplete (`min_periods` controls this).
- The backbone of smoothing, moving averages and time-series features.

**Try it:** use `.rolling(3).max()` or add `min_periods=1`.


```python
s = pd.Series([1, 3, 2, 5, 4, 7, 6])
print(s.rolling(3).mean())
print()
print(s.rolling(3).sum())
```

    0         NaN
    1         NaN
    2    2.000000
    3    3.333333
    4    3.666667
    5    5.333333
    6    5.666667
    dtype: float64
    
    0     NaN
    1     NaN
    2     6.0
    3    10.0
    4    11.0
    5    16.0
    6    17.0
    dtype: float64
    

## 38. cut and qcut - binning numbers

**What it does:** turns continuous numbers into categories (bins).

**Notes:**
- `pd.cut(ages, bins=[...], labels=[...])` bins by value ranges *you* choose.
- `pd.qcut(ages, q=4)` bins by quantiles - each bin has (approximately) the same number of rows.
- Result is a categorical Series; add `value_counts()` to see the distribution.

**Try it:** change `q=4` to `q=2`.


```python
ages = pd.Series([5, 12, 18, 25, 32, 45, 60, 70])
print(pd.cut(ages, bins=[0, 13, 20, 40, 100], labels=['child', 'teen', 'adult', 'senior']))
print()
print(pd.qcut(ages, q=4).value_counts().sort_index())
```

    0     child
    1     child
    2      teen
    3     adult
    4     adult
    5    senior
    6    senior
    7    senior
    dtype: category
    Categories (4, str): ['child' < 'teen' < 'adult' < 'senior']

    
    
    (4.999, 16.5]    2
    (16.5, 28.5]     2
    (28.5, 48.75]    2
    (48.75, 70.0]    2
    Name: count, dtype: int64
    

## 39. melt - wide to long

**What it does:** reshapes a "wide" table into the "long" format (the inverse of pivot).
    Long format is what most plotting and modeling libraries want.

**Notes:**
- `id_vars` are columns that stay as identifiers; every other column becomes a row.
- `var_name` / `value_name` name the two new columns.
- The inverse operation is `pivot_table` (example 28).

**Try it:** melt only the `'math'` column with `value_vars=['math']`.


```python
wide = pd.DataFrame({'name': ['Ann', 'Bob'], 'math': [90, 80], 'science': [85, 95]})
print(wide)
print()
print(wide.melt(id_vars='name', var_name='subject', value_name='score'))
```

      name  math  science
    0  Ann    90       85
    1  Bob    80       95
    
      name  subject  score
    0  Ann     math     90
    1  Bob     math     80
    2  Ann  science     85
    3  Bob  science     95
    

## 40. crosstab - counting combinations

**What it does:** counts how often each combination of two categories occurs - a contingency table.

**Notes:**
- `pd.crosstab(rows, cols)` is a grouped count reshaped - the go-to for category-vs-category exploration.
- `normalize='index'` (per row), `'columns'` or `'all'` turns counts into proportions.
- `margins=True` adds row/column totals.

**Try it:** add `normalize='index'` and check each row sums to 1.


```python
df = pd.DataFrame({
    'gender': ['M', 'F', 'M', 'F', 'M', 'F'],
    'team': ['A', 'A', 'B', 'B', 'A', 'B'],
})
print(pd.crosstab(df['gender'], df['team']))
print()
print(pd.crosstab(df['gender'], df['team'], normalize='index').round(2))
```

    team    A  B
    gender      
    F       1  2
    M       2  1

    
    
    team       A     B
    gender            
    F       0.33  0.67
    M       0.67  0.33
    
