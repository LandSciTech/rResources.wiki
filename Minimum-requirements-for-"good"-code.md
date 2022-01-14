
## Style
Aspirational standard: https://style.tidyverse.org/. It is not necessary to follow every detail exactly. 

Key points:
* Pick a naming convention and stick to it. tidyverse uses snake_case but our old code uses camelCase so stick to that for now.
* Use meaningful names that are consistent
* Keep script to max 80 characters wide. 
    * Under Tools>Global Options>Code>Display you can add a margin line at 80 char
    * Use ctrl-shift-/ to reflow comments to max 80 char
* Follow the spacing, indent, and assignment parts of the tidyverse guide
    * Place spaces around all infix operators (=, +, -, <-, etc.). The same rule applies when using = in function calls. Always put a space after a comma, and never before (just like in regular English). 
    * Rstudio will mostly indent for you. Use ctrl-i to fix indenting for a line or selection
    * Use <- for assignment not =. Use the shortcut alt-- to insert <- with spaces.
    * You can use ctrl-shift-A to style code but I don't like the way it breaks over lines so I use the `styler` addin to style a selection and then add line breaks manually.

``` r
# Good
average <- mean(feet / 12 + inches, na.rm = TRUE)

# Bad
average=mean(feet/12+inches,na.rm=TRUE)
```

## Reproducibility
All code should be reproducible on someone else's computer with minimal effort. 

Best practices

* [Never use setwd().](https://www.tidyverse.org/blog/2017/12/workflow-vs-script/) Set up your project so that all the files you need are in a folder within the project. If you need to get data that is outside the project use:
```
datPth <- “path/to/data/folder”
myData <- read.csv(file.path(datPth, “myData.csv”))  
```
* Put all sourced files, hardcoded variables and any paths that might need to be changed at the top of the script. 

* Don't save your workspace. In Rstudio under Tools > Global Options > General uncheck restore workspace and set save workspace to never. Don’t use save() either. If there is an object that took awhile to create and you need it for another script use `saveRDS()` to save the individual objects or better yet save it to a normal file (tif, csv, shp, …) since these will be easier to reuse. 

* Always put all `library()` calls at the top of the page. Don't use `require()`. Don't use `package::fun()` in analysis scripts because then it is not clear the package is needed at the top of the script. 

* For managing packages the best thing would probably be to use [renv](https://rstudio.github.io/renv/articles/renv.html) but we have not made that part of our regular workflows yet. In general we try to keep packages and R fairly up-to-date so we are all using the most recent versions.

## General
* Avoid repetition. Use [functions](https://r4ds.had.co.nz/functions.html) and [loops or iteration functions (eg `apply`, `purrr::map`)](https://r4ds.had.co.nz/iteration.html)
* Comment your code. Try to focus on the why instead of what the code is doing. If you use clear names and functional programming the what should be apparent. You can make sections in a large document to structure it with:

``` r
# Load data #--------------------------

# Prepare data #-----------------------

# Run model #--------------------------

```