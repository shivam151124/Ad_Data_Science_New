# IQR-Based Outlier Detection

## Project Overview

This project uses the Interquartile Range (IQR) method to detect and remove outliers from the `rank` column of a dataset using Python and Pandas.

## Objective

* Identify outliers in the dataset.
* Calculate Q1, Q3, and IQR.
* Determine the lower and upper limits.
* Separate outliers from clean data.
* Create a cleaned DataFrame without outliers.

## Technologies Used

* Python
* Pandas
* Jupyter Notebook

## Methodology

1. Select the `rank` column from the dataset.

2. Calculate Q1 (25th percentile).

3. Calculate Q3 (75th percentile).

4. Calculate IQR using the formula:

   `IQR = Q3 - Q1`

5. Calculate the lower and upper limits:

   `Lower Limit = Q1 - 1.5 * IQR`

   `Upper Limit = Q3 + 1.5 * IQR`

6. Identify values below the lower limit or above the upper limit as outliers.

7. Create a cleaned DataFrame by removing the outliers.

## Python Code

```python
columnname = 'rank'

Q1 = df[columnname].quantile(0.25)
Q3 = df[columnname].quantile(0.75)

IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

outliers = df[
    (df[columnname] < lower) |
    (df[columnname] > upper)
]

clean_iqr = df[
    (df[columnname] >= lower) &
    (df[columnname] <= upper)
]

print(f"Cleaned DataFrame rows: {len(clean_iqr)}")
print("Q1:", Q1)
print("Q3:", Q3)
print("IQR:", IQR)
print("Lower Limit:", lower)
print("Upper Limit:", upper)
print("Outliers:")
print(outliers)
print(outliers[columnname])
print("Number of outliers:", len(outliers))
```

## Output

The program displays:

* Q1 and Q3 values
* IQR value
* Lower and upper limits
* Detected outliers
* Number of outliers
* Number of rows in the cleaned DataFrame

## Conclusion

The IQR method helps identify and remove extreme values from the `rank` column. The resulting `clean_iqr` DataFrame contains the records that fall within the calculated limits. This cleaned data can be used for further data analysis and preprocessing.
