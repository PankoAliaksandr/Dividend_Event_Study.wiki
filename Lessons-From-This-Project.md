# Lessons learnt from this project:

## General Lessons:

1. R Shiny is a great tool to create a user interface when working with R. Use it in all projects.
2. R Shiny can be also combined with R-markdown.
3. Debug simple code -> easy; Debug R Shiny app -> So-So; Debug R Shiny inside .Rmd -> impossible. 
4. User input validation is very important part and sometimes can be tricky. Always check available input parameter range and use messages and exceptions. Make mental experiment with extreme values of user input parameters.
5. Packages installation could be also tricky, make sure that all the packages are consistent.

## Code Lessons:
1. Be careful with variables types. R sometimes changes output type that can be unexpected. If your function takes dataframe as input, make sure that it is really data.frame 
```R
if(class(ExDiv_dates) != "data.frame"){
    stop("Divident dates is not in data.frame format")
  }
```

2. Bloomberg has fairly easy API, almost the same as in Excel
3. xts can be easily binded together using:
```R
abn_ret_all <- NULL
abn_ret_all <- cbind(abn_ret_all, abn_ret_single_column) 
```
4. Pay attention to names after lapply() and other buil-in functions. Sometimes column names are changed, Bloomberg even mixes the columns up! (so do not use indices  like df[,c(4,5)], since in this case you can never notice the error. Check return list names -> they must be correct.
5. Everytime use **drop = FALSE** in such statements:
    **abnorm_ret_all_xts[ ,stock_name, drop = FALSE]**
This part makes sure that in any case the output will be still a data.frame (see point 1)
6. Be careful with statistical tests. Make sure the assumptions are correct and use **tryCatch**, since sometimes user input from Shiny for example leads to inappropriate input for a test.
7. Overall, avoid names with spaces, since after some operations name 'Ex Date' will become 'Ex.Date' automatically.
