## Exploratory Data Analysis
* **df.describe()** provides summary statistics of numerical features
   * 'mean' is the average of values
   * 'std' is the standard deviation 
   *  min, max    
* **df.hist()** plots histograms
   * Useful in identifying outliers or unexpected values in sample
   * Many types of distributions(Normal, Uniform, chi-square,F
* **df.corr()** calculates a correlation matrix
   * Correlation is the relationship between two variable.
   * values from correlation rage from -1.0 to 1.0

Common commands
* `df = pd.DataFrame(dataset)`
* `df.to_csv("ouput.csv", index=False)`
* `df.head()`
* `df.describe`
* `cor = df.select_dtypes(include=['float64','int64'])`
* `cor.corr()`
* `df.hist()`

