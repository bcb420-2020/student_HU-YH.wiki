# Objective
Review R and bioinformatics basics for quiz

# Note

## Logical Operator in R

* Mostly same to other programming language

* Logical operations over vector are special. & and | operator will return a vector consist of TRUE and FALSE, obtained by evaulating corresponding elements of the given vector. && and || are special logical operators, these two operators will return a single logical variable. For &&, if there was one FALSE, result is FALSE; for || if there was one TRUE, result is TRUE.


## Subsetting in R

* R is different from other programming laguage, index start from **1** instead of **0**.

* Subset index x from a vector

`vector[x]`

* Subset row x column y from a datafrom or matrix. **x** or **y** can be removed, result in subsetting given column or given row. The comma can not be removed. Negative number means remove correponding row or column.
 
`data[x,y]`

* We can use logical operation to subset. Basically, the logical expression inside return a vector of TRUE and FALSE, entry correspond to TRUE will be extracted.

`data[data$col1>0]`

* Subsetting by column number or row number will produce a list object, which make further manipulation complicated. For the sake of life quality, use $ and column name would be better.

`data$col1`

## String Operation in R

* gsub(), grep() functions. More built-in function can be found by calling help in R. Or use function from **stringr**

### Regular Expression

* **^** means start of string

* **$** means end of string

* **.** means any matches

* Add **\** first if want to use special characters as themselves such as the 3 mentioned above.

* For a set of possible matches at a certain position, use []. For example ,the following expression means starts with letters

`^[A-Z]`

##

# Next step

Looking for dataset for assignment 1.