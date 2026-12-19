# Retrieve a remotely read parquet file of Bioconductor build data

Bioconductor Build results are at times cumbersome to work with and
interrogate. Parquet files of condensed reports are provided remotely.
These functions read the remote parquet files using the arrow package
and return a tibble. Once retrieved the table is stored in a custom
environment for easy quick reference either to use ad hocly or within
pre-defined queries provided by this package.

## Usage

``` r
get_bbs_table(tblname = c("build_summary", "info", "propagation_status"))
```

## Arguments

- tblname:

  A valid parquet file name. Currently available: build_summary, info,
  or propagation_status.

## Value

returns a tibble.

## Details

The get_bbs_table returns a tibble but is also saved in a custom
environment for quick easy subsequent reference. There are three tables
available and can be specified in get_bbs_table: build_summary, info, or
propagation_status. build_summary returns a tibble with the results of
each stage of the Bioconductor build process. info returns a tibble with
information regarding the package maintainer and git commit status.
propagation_status returns a tibble with data on if a package propagated
to the community.

## See also

get_all_bbs_tables

## Author

Lori Shepherd

## Examples

``` r
info <- get_bbs_table("info")
#> Using cached table 'info'
info
#> # A tibble: 1,911,724 × 9
#>    Package Version Maintainer MaintainerEmail git_url git_branch git_last_commit
#>    <chr>   <chr>   <chr>      <chr>           <chr>   <chr>      <chr>          
#>  1 annota… 1.37.0  Bioconduc… maintainer at … https:… devel      77a311d        
#>  2 arrays  1.39.0  Bioconduc… maintainer at … https:… devel      20e33cd        
#>  3 BP4RNA… 1.23.0  Shanwen S… sunshanwen at … https:… devel      c76cfd2        
#>  4 CAGEWo… 1.29.0  Malte Tho… maltethodberg … https:… devel      dcacfde        
#>  5 chipse… 1.37.0  Aaron Lun  infinite.monke… https:… devel      4316cbe        
#>  6 csawUs… 1.29.0  Aaron Lun  infinite.monke… https:… devel      1a71265        
#>  7 cytofW… 1.37.0  Mark D. R… mark.robinson … https:… devel      bd00dfc        
#>  8 EGSEA1… 1.37.0  Matthew R… mritchie at we… https:… devel      61bf37a        
#>  9 ExpHun… 1.21.0  James Per… jimrperkins at… https:… devel      b351f29        
#> 10 Expres… 1.39.0  Karthikey… karthikeyanm60… https:… devel      1a71bf2        
#> # ℹ 1,911,714 more rows
#> # ℹ 2 more variables: git_last_commit_date <dttm>, report_md5 <chr>

library(dplyr)
# all the package Lori Shepherd maintains
info |> filter(Maintainer == "Lori Shepherd") |> distinct(Package)
#> # A tibble: 3 × 1
#>   Package          
#>   <chr>            
#> 1 BiocBuildReporter
#> 2 BiocFileCache    
#> 3 BiocMaintainerApp

```
