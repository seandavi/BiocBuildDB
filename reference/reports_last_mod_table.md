# Get the last_modified_date for all current report.tgz

Get the last_modified_date for all current report.tgz

## Usage

``` r
reports_last_mod_table()
```

## Value

A data frame with one row per report.tgz file

## Author

Sean Davis \<seandavi@gmail.com\>

## Examples

``` r
res = reports_last_mod_table()
res
#> # A tibble: 130 × 2
#>    url                                                       last_modified      
#>    <chr>                                                     <dttm>             
#>  1 https://bioconductor.org/checkResults/3.25/bioc-LATEST/r… 2026-12-18 19:56:00
#>  2 https://bioconductor.org/checkResults/3.25/data-experime… 2026-12-17 20:28:22
#>  3 https://bioconductor.org/checkResults/3.25/workflows-LAT… 2026-12-18 22:24:28
#>  4 https://bioconductor.org/checkResults/3.25/books-LATEST/… 2026-12-18 19:55:42
#>  5 https://bioconductor.org/checkResults/3.24/bioc-LATEST/r… 2026-12-18 19:55:59
#>  6 https://bioconductor.org/checkResults/3.24/bioc-gpu-LATE… 2026-12-19 08:25:49
#>  7 https://bioconductor.org/checkResults/3.24/data-annotati… 2026-12-16 12:27:25
#>  8 https://bioconductor.org/checkResults/3.24/data-experime… 2026-12-17 23:29:24
#>  9 https://bioconductor.org/checkResults/3.24/workflows-LAT… 2026-12-15 22:25:39
#> 10 https://bioconductor.org/checkResults/3.24/books-LATEST/… 2026-12-18 20:43:46
#> # ℹ 120 more rows
```
