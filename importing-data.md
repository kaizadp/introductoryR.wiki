<img align="right" width = 500 src="https://github.com/kaizadp/introductoryR/blob/master/images/wiki/data_startrek.jpg">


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
