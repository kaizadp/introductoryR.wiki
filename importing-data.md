<img align="right" width = 400 src="https://github.com/kaizadp/introductoryR/blob/master/images/wiki/data_startrek.jpg">


### to import .csv files

```
read.csv("FILE/PATH/AND/NAME")
```

or

```
read_csv("FILE/PATH/AND/NAME")
```


### to import .xlsx or .xls files

```
library(readxl)
read_excel("FILE/PATH/AND/NAME", sheet = "SHEETNAME")
```


### to import .txt files

```
read_table("FILE/PATH/AND/NAME")
```


#### note:
- Make sure you enter the correct path and name, *including upper/lower case and special characters* .
- Sometimes, you may have a ~weird~ atypical file format/encoding, in which case you may need to play with different options or encoding arguments. [Google is your friend](https://twitter.com/effinbirds/status/934926651678486528).


### to copy data into R (without importing an entire file)

In Excel, copy the region of interest. Then, run the line below to bring in the data from the clipboard.

```
x = read.table(pipe("pbpaste"), sep="\t", header = TRUE, na = "")
```
