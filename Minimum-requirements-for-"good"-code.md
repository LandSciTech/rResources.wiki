
## Style
Aspirational standard: https://style.tidyverse.org/. It is not necessary to follow every detail exactly. 

Key points:
* Pick a naming convention and stick to it. tidyverse uses snake_case but our old code uses camelCase so stick to that for now.
* Use meaningful names that are consistent
* Keep script to max 80 characters wide. 
    * Under Tools>Global Options>Code>Display you can add a margin line at 80 char
    * Use ctrl-shift-/ to reflow comments to max 80 char
* Follow the spacing and assignment parts of the tidyverse guide
    * Place spaces around all infix operators (=, +, -, <-, etc.). The same rule applies when using = in function calls. Always put a space after a comma, and never before (just like in regular English). Use <- for assignment not =. Use the shortcut alt-- to insert <- with spaces.

``` r
# Good
average <- mean(feet / 12 + inches, na.rm = TRUE)

# Bad
average=mean(feet/12+inches,na.rm=TRUE)
```