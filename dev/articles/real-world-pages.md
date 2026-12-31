# Real-world pages: long tables, lists and text

The other guides use small, made-up snippets. This one works on real,
plain, old-style pages: CRAN’s own package lists and mirror list, the R
FAQ, Project Gutenberg’s top-100 lists, and the directory listings web
servers write. They are the kind of page zuhtml is built for: large,
table- and list-shaped, and written long before anyone thought of them
as data.

This article is built with the package website only, because it fetches
live pages. The numbers in it are from the day the site was last built.

``` r

library(zuhtml)
```

zuhtml never downloads anything. Each page is fetched once into a
temporary file, with a few retries for a busy server, and
[`html_read()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_parse.md)
parses the file:

``` r

fetched <- new.env()
fetch <- function(url) {
  if (!is.null(fetched[[url]])) {
    return(fetched[[url]])
  }
  path <- tempfile(fileext = ".html")
  for (attempt in 1:4) {
    ok <- tryCatch({
      utils::download.file(url, path, quiet = TRUE, mode = "wb")
      TRUE
    }, error = function(e) FALSE)
    if (ok) break
    if (attempt < 4) Sys.sleep(5 * attempt)
  }
  fetched[[url]] <- if (ok) path else NA_character_
}
cran <- "https://cran.r-project.org/"
```

## A long table: every CRAN package

`available_packages_by_name.html` is one table with a row per package,
about 25,000 rows and several megabytes of HTML.

``` r

by_name <- html_read(
  fetch(paste0(cran, "web/packages/available_packages_by_name.html")),
  base_url = paste0(cran, "web/packages/available_packages_by_name.html")
)
html_info(by_name)[c("nodes", "input_bytes", "native_bytes")]
#> $nodes
#> [1] 236344
#> 
#> $input_bytes
#> [1] 4346130
#> 
#> $native_bytes
#> [1] 14141534

packages <- html_tables(by_name)[[1]]
dim(packages)
#> [1] 26251     2
head(packages)
#>            V1
#> 1            
#> 2    AATtools
#> 3      ABACUS
#> 4     ABC.RAP
#> 5  ABCDscores
#> 6 ABCanalysis
#>                                                                          V2
#> 1                                                                          
#> 2          Reliability and Scoring Routines for the Approach-Avoidance Task
#> 3      Apps Based Activities for Communicating and Understanding Statistics
#> 4                                  Array Based CpG Region Analysis Pipeline
#> 5 Summary Scores of the Adolescent Brain Cognitive Development (ABCD) Study
#> 6                                                     Computed ABC Analysis
```

The table has no header row, so the columns are `V1` and `V2`, and a few
rows are empty: they are the targets of the A-to-Z index at the top of
the page. The markup says so, which makes a more precise extraction
possible. The index rows carry an `id`, the package rows do not, and
each package row has a link:

``` r

rows <- html_elements(by_name, "table tr:not([id])")
length(rows)
#> [1] 26225

packages <- data.frame(
  package = html_text_clean(html_element(rows, "td:first-child")),
  title = html_text_clean(html_element(rows, "td:nth-child(2)")),
  url = html_url(html_element(rows, "a"))
)
head(packages, 3)
#>    package                                                                title
#> 1 AATtools     Reliability and Scoring Routines for the Approach-Avoidance Task
#> 2   ABACUS Apps Based Activities for Communicating and Understanding Statistics
#> 3  ABC.RAP                             Array Based CpG Region Analysis Pipeline
#>                                                           url
#> 1 https://cran.r-project.org/web/packages/AATtools/index.html
#> 2   https://cran.r-project.org/web/packages/ABACUS/index.html
#> 3  https://cran.r-project.org/web/packages/ABC.RAP/index.html
```

[`html_element()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_elements.md)
returns one result per row, so the three columns line up even if some
row lacked a link.
[`html_url()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_url.md)
resolves the relative `../../web/packages/...` links against the page’s
address.

With a data frame, the rest is ordinary R:

``` r

first <- toupper(substr(packages$package, 1, 1))
head(sort(table(first), decreasing = TRUE))
#> first
#>    S    R    C    M    P    G 
#> 2968 2475 2118 2077 1871 1559
head(packages$package[grepl("\\bshiny\\b", packages$title, ignore.case = TRUE)])
#> [1] "AMPLE"                "AdverseEvents"        "AlleloBin"           
#> [4] "AssociationExplorer2" "AssumpSure"           "AtlasMaker"
```

## A table with a header: packages by publication date

The same list sorted by date has a header row, so
[`html_table()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_table.md)
names the columns itself:

``` r

by_date <- html_read(
  fetch(paste0(cran, "web/packages/available_packages_by_date.html"))
)
recent <- html_tables(by_date)[[1]]
names(recent)
#> [1] "Date"    "Package" "Title"
head(recent, 3)
#>         Date    Package
#> 1 2026-12-30     CoxRTL
#> 2 2026-12-30    cpv2017
#> 3 2026-12-30 hovercraft
#>                                                                        Title
#> 1 Deployment-Oriented Recalibrated Transfer Learning for Survival Prediction
#> 2                Microdata of the 2017 Population and Housing Census of Peru
#> 3          Interactive, Themeable Tooltips that Pin, Expand and Host Widgets

year <- substr(recent$Date, 1, 4)
tail(table(year), 8)
#> year
#>  2019  2020  2021  2022  2023  2024  2025  2026 
#>   567   853  1104  1586  2157  2573  4662 11247
```

Dates stay character, as every cell does: convert them when you know
they are dates.

``` r

range(as.Date(recent$Date))
#> [1] "2011-09-07" "2026-12-30"
```

## Many small tables: CRAN mirrors

The mirror list is a definition list: each `<dt>` names a country, and
the `<dd>` after it holds a table of that country’s mirrors.

``` r

mirrors_page <- html_read(fetch(paste0(cran, "mirrors.html")))
countries <- html_elements(mirrors_page, "dt")
length(countries)
#> [1] 43
head(html_text_clean(countries))
#> [1] "0-Cloud"   "Argentina" "Australia" "Austria"   "Belgium"   "Brazil"
```

[`html_next_sibling()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_children.md)
is aligned, one result per `<dt>`, so each country’s table can be read
beside its name:

``` r

mirrors <- do.call(rbind, lapply(countries, function(dt) {
  tab <- html_element(html_next_sibling(dt), "table")
  rows <- html_table(tab, header = FALSE)
  data.frame(country = html_text_clean(dt), url = rows$V1, host = rows$V2)
}))
nrow(mirrors)
#> [1] 85
head(mirrors[, c("country", "url")])
#>     country                                    url
#> 1   0-Cloud           https://cloud.r-project.org/
#> 2 Argentina http://mirror.fcaglp.unlp.edu.ar/CRAN/
#> 3 Australia                 https://cran.csiro.au/
#> 4 Australia https://mirror.aarnet.edu.au/pub/CRAN/
#> 5 Australia        https://cran.ms.unimelb.edu.au/
#> 6   Austria                 https://cran.wu.ac.at/
sort(table(mirrors$country), decreasing = TRUE)[1:5]
#> 
#>     China       USA   Germany Australia    Brazil 
#>        14        10         7         3         3
```

## Lists of strings: Project Gutenberg’s top 100

Project Gutenberg’s top-100 page has six ordered lists, each under a
heading:

``` r

top <- html_read(fetch("https://www.gutenberg.org/browse/scores/top"))
html_text_clean(html_elements(top, "h2"))
#> [1] "Top 100 EBooks yesterday"     "Top 100 Authors yesterday"   
#> [3] "Top 100 EBooks last 7 days"   "Top 100 Authors last 7 days" 
#> [5] "Top 100 EBooks last 30 days"  "Top 100 Authors last 30 days"
```

[`html_list()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_list.md)
reads one list into a character vector, one string per item. The lists
are the `<ol>`s right after a heading, and
[`html_previous_sibling()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_children.md),
being aligned, gives each list’s heading:

``` r

ols <- html_elements(top, "h2 + ol")
lists <- lapply(ols, html_list)
names(lists) <- html_text_clean(html_previous_sibling(ols))
lengths(lists)
#>     Top 100 EBooks yesterday    Top 100 Authors yesterday 
#>                          100                          100 
#>   Top 100 EBooks last 7 days  Top 100 Authors last 7 days 
#>                          100                          100 
#>  Top 100 EBooks last 30 days Top 100 Authors last 30 days 
#>                          100                          100
head(lists[["Top 100 EBooks yesterday"]])
#> [1] "Pride and Prejudice by Jane Austen (12691)"                                   
#> [2] "Alice's Adventures in Wonderland by Lewis Carroll (8175)"                     
#> [3] "Moby Dick; Or, The Whale by Herman Melville (7037)"                           
#> [4] "The Adventures of Sherlock Holmes by Arthur Conan Doyle (5776)"               
#> [5] "Frankenstein; or, The modern Prometheus by Mary Wollstonecraft Shelley (5584)"
#> [6] "War and Peace by graf Leo Tolstoy (5296)"
```

Each item is a string of the form “Title by Author (downloads)”. Plain
string handling turns a list into a data frame:

``` r

books <- lists[["Top 100 EBooks last 30 days"]]
m <- regmatches(books, regexec("^(.*) by (.*) \\(([0-9]+)\\)$", books))
ok <- lengths(m) == 4
top30 <- data.frame(
  title = vapply(m[ok], `[`, "", 2),
  author = vapply(m[ok], `[`, "", 3),
  downloads = as.integer(vapply(m[ok], `[`, "", 4))
)
head(top30)
#>                                                          title
#> 1                                          Pride and Prejudice
#> 2                             Alice's Adventures in Wonderland
#> 3                                     Moby Dick; Or, The Whale
#> 4                      Frankenstein; or, The modern Prometheus
#> 5                            The Adventures of Sherlock Holmes
#> 6 A Christmas Carol in Prose; Being a Ghost Story of Christmas
#>                        author downloads
#> 1                 Jane Austen    255494
#> 2               Lewis Carroll    168172
#> 3             Herman Melville    152876
#> 4 Mary Wollstonecraft Shelley    130053
#> 5          Arthur Conan Doyle    117508
#> 6             Charles Dickens    111853
```

A few items have no author, and the pattern skips them (2 this time).

## Text: the R FAQ

The R FAQ is a long page of prose, lists and code. Its headings are the
table of contents:

``` r

faq <- html_read(fetch(paste0(cran, "doc/FAQ/R-FAQ.html")))
headings <- html_text_clean(html_elements(faq, "h2, h3"))
length(headings)
#> [1] 95
head(sub(" \u00b6$", "", headings), 8)
#> [1] "Table of Contents"           "1 Introduction"             
#> [3] "1.1 Legalese"                "1.2 Obtaining this document"
#> [5] "1.3 Citing this document"    "1.4 Notation"               
#> [7] "1.5 Feedback"                "2 R Basics"
```

(The `¶` is the text of the permalink next to each heading.)

Each numbered section is a `div` holding its heading, its paragraphs and
a navigation bar, which is itself a paragraph, `<p class="nav-panel">`.
Reading every section into a list of paragraph strings takes one aligned
call for the titles and one
[`lapply()`](https://rdrr.io/r/base/lapply.html) for the bodies.
`:scope > p:not(.nav-panel)` keeps the section’s own paragraphs, not
those of nested elements, and leaves out the navigation bar:

``` r

sections <- html_elements(faq, "div.section-level-extent")
titles <- sub(" \u00b6$", "", html_text_clean(html_element(sections, "h3")))
paragraphs <- lapply(sections, function(s) {
  html_text_clean(html_elements(s, ":scope > p:not(.nav-panel)"))
})
names(paragraphs) <- titles
length(paragraphs)
#> [1] 84
paragraphs[["2.1 What is R?"]]
#> [1] "R is a system for statistical computation and graphics. It consists of a language plus a run-time environment with graphics, a debugger, access to certain system functions, and the ability to run programs stored in script files."                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                
#> [2] "The design of R has been heavily influenced by two existing languages: Becker, Chambers & Wilks’ S (see What is S?) and Sussman’s Scheme. Whereas the resulting language is very similar in appearance to S, the underlying implementation and semantics are derived from Scheme. See What are the differences between R and S?, for further details."                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               
#> [3] "The core of R is an interpreted computer language which allows branching and looping as well as modular programming using functions. Most of the user-visible functions in R are written in R. It is possible for the user to interface to procedures written in the C, C++, or FORTRAN languages for efficiency. The R distribution contains functionality for a large number of statistical procedures. Among these are: linear and generalized linear models, nonlinear regression models, time series analysis, classical parametric and nonparametric tests, clustering and smoothing. There is also a large set of functions which provide a flexible graphical environment for creating various kinds of data presentations. Additional modules (“add-on packages”) are available for a variety of specific purposes (see R Add-On Packages)."
#> [4] "R was initially written by Ross Ihaka and Robert Gentleman at the Department of Statistics of the University of Auckland in Auckland, New Zealand. In addition, a large group of individuals has contributed to R by sending code and bug reports."                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
#> [5] "Since mid-1997 there has been a core group (the “R Core Team”) who can modify the R source code archive, currently consisting of"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
#> [6] "plus Heiner Schwarte up to October 1999, Guido Masarotto up to June 2003, Stefano Iacus up to July 2014, Seth Falcon up to August 2015, Duncan Murdoch up to September 2017, Martin Morgan up to June 2021, Douglas Bates up to March 2024, and Friedrich Leisch up to April 2024."                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  
#> [7] "R has a home page at https://www.R-project.org/. It is free software distributed under a GNU-style copyleft, and an official part of the GNU project (“GNU S”)."
```

[`html_text_clean()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_text_clean.md)
collapses whitespace and drops markup, which suits prose. For code,
[`html_text()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_text.md)
keeps the text exactly as written:

``` r

code <- html_elements(faq, "pre.example-preformatted")
length(code)
#> [1] 73
cat(html_text(code[[1]]))
#> @Misc{,
#>   author        = {Kurt Hornik and the R Core Team},
#>   title         = {{R} {FAQ}},
#>   year          = {2026},
#>   url           = {https://CRAN.R-project.org/doc/manuals/R-FAQ.html}
#> }
```

Lists inside the prose come out one string per item:

``` r

bullets <- html_elements(faq, "div.section-level-extent ul")
length(bullets)
#> [1] 8
html_list(bullets[[1]])
#> [1] "How can R be installed (Unix-like)" "How can R be installed (Windows)"  
#> [3] "How can R be installed (Mac)"
```

To keep a section’s structure (headings, lists, code and links) rather
than just its text,
[`html_markdown()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_markdown.md)
writes it as Markdown. Links are resolved against the page’s address,
which
[`html_read()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_parse.md)
does not know, so the page is parsed again with a `base_url`. The
navigation bar and the rule under it are left out by selecting the
section’s other children:

``` r

faq_url <- paste0(cran, "doc/FAQ/R-FAQ.html")
faq <- html_read(fetch(faq_url), base_url = faq_url)
sections <- html_elements(faq, "div.section-level-extent")
s <- sections[startsWith(html_text_clean(html_element(sections, "h3")),
                         "2.7 ")]
parts <- html_elements(s, ":scope > :not(.nav-panel):not(hr)")
cat(head(html_markdown(parts), 7), sep = "\n\n")
```

    #> ### 2.7 What documentation exists for R? [¶](https://cran.r-project.org/doc/FAQ/R-FAQ.html#What-documentation-exists-for-R_003f-1)
    #> 
    #> Online documentation for most of the functions and variables in R exists, and can be printed on-screen by typing `help(name)` (or `?name`) at the R prompt, where name is the name of the topic help is sought for. (In the case of unary and binary operators and control-flow special forms, the name may need to be quoted.)
    #> 
    #> This documentation can also be made available as one reference manual for on-line reading in HTML and PDF formats, and as hardcopy via LaTeX, see [How can R be installed?](https://cran.r-project.org/doc/FAQ/R-FAQ.html#How-can-R-be-installed_003f). An up-to-date HTML version is always available for web browsing at [https://stat.ethz.ch/R-manual/](https://stat.ethz.ch/R-manual/).
    #> 
    #> The R distribution also comes with the following manuals.
    #> 
    #> - “An Introduction to R” (`R-intro`) includes information on data types, programming elements, statistical modeling and graphics. This document is based on the “Notes on S-PLUS” by Bill Venables and David Smith.
    #> - “Writing R Extensions” (`R-exts`) currently describes the process of creating R add-on packages, writing R documentation, R’s system and foreign language interfaces, and the R API.
    #> - “R Data Import/Export” (`R-data`) is a guide to importing and exporting data to and from R.
    #> - “The R Language Definition” (`R-lang`), a first version of the “Kernighan & Ritchie of R”, explains evaluation, parsing, object oriented programming, computing on the language, and so forth.
    #> - “R Installation and Administration” (`R-admin`).
    #> - “R Internals” (`R-ints`) is a guide to R’s internal structures. (Added in R 2.4.0.)
    #> 
    #> An annotated bibliography (BibTeX format) of R-related publications can be found at
    #> 
    #> ```
    #> https://www.R-project.org/doc/bib/R.bib
    #> ```

The Markdown renders back to the same structure. For example, with the
commonmark package, which zuhtml does not depend on:

``` r

back <- html_parse(commonmark::markdown_html(
  paste(html_markdown(parts), collapse = "\n\n")
))
html_text_clean(html_elements(back, "h3"))
#> [1] "2.7 What documentation exists for R? ¶"
length(html_elements(back, "li"))
#> [1] 6
length(html_elements(back, "pre"))
#> [1] 1
```

## Directory listings

Web servers that list a directory’s files write the oldest-style pages
of all: a title “Index of /path”, a link to the parent directory at the
top, then one line per file. There are two common layouts, and both are
easy to read with the right tool.

### Listings as tables

Apache’s fancy index, used by CRAN and by GNU’s mirror, is a table: a
header row, a row holding only a rule (`<hr>`), then one row per entry,
the first being “Parent Directory”.

``` r

r4_url <- paste0(cran, "src/base/R-4/")
r4 <- html_read(fetch(r4_url), base_url = r4_url)
html_text_clean(html_element(r4, "title"))
#> [1] "Index of /src/base/R-4"

listing <- html_tables(r4)[[1]]
head(listing, 3)
#>   V1             Name    Last modified Size Description
#> 1    Parent Directory                     -            
#> 2      R-4.0.0.tar.gz 2020-04-24 09:05  32M            
#> 3      R-4.0.1.tar.gz 2020-06-06 09:05  32M
```

Both leading rows are all `<th>` cells, so
[`html_table()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_table.md)
takes them as the header; the rule row is empty and adds nothing to the
names. The first column holds only an icon. Its `alt` text says what
each entry is, which the table’s cleaned text cannot see, so read it
separately, starting from the link in each entry’s second cell:

``` r

entries <- html_elements(r4, "tr td:nth-child(2) a")
kind <- html_attr(html_element(html_parent(html_parent(entries)), "img"), "alt")
table(kind)
#> kind
#>       [   ] [PARENTDIR] 
#>          41           1

files <- data.frame(
  name = html_text(entries),
  url = html_url(entries),
  kind = kind
)
files <- files[files$kind != "[PARENTDIR]", ]
tail(files, 3)
#>              name                                                    url  kind
#> 40 R-4.6.1.tar.xz https://cran.r-project.org/src/base/R-4/R-4.6.1.tar.xz [   ]
#> 41 R-4.6.2.tar.gz https://cran.r-project.org/src/base/R-4/R-4.6.2.tar.gz [   ]
#> 42 R-4.6.2.tar.xz https://cran.r-project.org/src/base/R-4/R-4.6.2.tar.xz [   ]
```

The parent-directory link is an absolute path, `/src/base/`, and
[`html_url()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_url.md)
resolves it against the listing’s address, so walking up a level is one
more
[`html_read()`](https://pedrobtz.github.io/zuhtml/dev/reference/html_parse.md):

``` r

parent_url <- html_url(html_element(r4, "a:not([href^='?'])"))
parent_url
#> [1] "https://cran.r-project.org/src/base/"
parent <- html_read(fetch(parent_url), base_url = parent_url)
# Subdirectories end in "/"; the parent link is absolute, the rest are not.
subdirs <- html_elements(
  parent, "tr td:nth-child(2) a[href$='/']:not([href^='/'])"
)
html_text(subdirs)
#> [1] "Historic/" "R-0/"      "R-1/"      "R-2/"      "R-3/"      "R-4/"
```

The sizes (`32M`) are text. A small helper turns the suffixes into
bytes:

``` r

size_bytes <- function(x) {
  x <- trimws(x)
  mult <- c(K = 2^10, M = 2^20, G = 2^30)[substring(x, nchar(x))]
  num <- suppressWarnings(as.numeric(sub("[KMG]$", "", x)))
  ifelse(is.na(mult), num, num * mult)
}
listing <- listing[grepl("tar\\.gz$", listing$Name), ]
listing$bytes <- size_bytes(listing$Size)
head(listing[, c("Name", "Last modified", "bytes")], 3)
#>             Name    Last modified    bytes
#> 2 R-4.0.0.tar.gz 2020-04-24 09:05 33554432
#> 3 R-4.0.1.tar.gz 2020-06-06 09:05 33554432
#> 4 R-4.0.2.tar.gz 2020-06-22 09:05 33554432
```

### Listings as preformatted text

nginx, which serves kernel.org, writes the listing inside one `<pre>`: a
link, then plain text with the date and size, then a newline, for each
file.

    <pre><a href="../">../</a>
    <a href="ChangeLog-6.0">ChangeLog-6.0</a>        03-Oct-2022 05:09     14M

There is no cell to select for the date. It is the text node after each
link, and `html_next_sibling(..., elements_only = FALSE)` returns
exactly that, one per link, aligned:

``` r

kernel_url <- "https://cdn.kernel.org/pub/linux/kernel/v6.x/"
kernel <- html_read(fetch(kernel_url), base_url = kernel_url)
links <- html_elements(kernel, "pre > a:not([href='../'])")
length(links)
#> [1] 3953

after <- html_text(html_next_sibling(links, elements_only = FALSE))
fields <- strsplit(trimws(after), "[[:space:]]+")
head(fields, 3)
#> [[1]]
#> [1] "-"
#> 
#> [[2]]
#> [1] "-"
#> 
#> [[3]]
#> [1] "03-Oct-2022" "05:09"       "14M"

is_file <- lengths(fields) == 3
releases <- data.frame(
  name = html_text(links)[is_file],
  date = vapply(fields[is_file], `[`, "", 1),
  size = size_bytes(vapply(fields[is_file], `[`, "", 3)),
  url = html_url(links[is_file])
)
tarballs <- releases[grepl("^linux-6\\.[0-9.]+\\.tar\\.xz$", releases$name), ]
nrow(tarballs)
#> [1] 790
tail(tarballs[, c("name", "date", "size")], 3)
#>                      name        date      size
#> 3154 linux-6.19.12.tar.xz 11-Apr-2026 156237824
#> 3157 linux-6.19.13.tar.xz 18-Apr-2026 156237824
#> 3160 linux-6.19.14.tar.xz 22-Apr-2026 156237824
```

The dates are written like `03-Oct-2022`; month names are English
whatever the locale, so parse them in the C locale:

``` r

old <- Sys.getlocale("LC_TIME")
invisible(Sys.setlocale("LC_TIME", "C"))
tarballs$date <- as.Date(tarballs$date, format = "%d-%b-%Y")
invisible(Sys.setlocale("LC_TIME", old))
range(tarballs$date)
#> [1] "2022-10-03" "2026-12-30"
```

Apache writes the same preformatted layout when fancy indexing is on but
tables are off, as on archive.apache.org. The header links there sort
the listing (`?C=N;O=D`), and an attribute selector leaves them out:

``` r

httpd_url <- "https://archive.apache.org/dist/httpd/"
httpd <- html_read(fetch(httpd_url), base_url = httpd_url)
all_links <- html_elements(httpd, "pre a")
head(html_text(all_links), 5)
#> [1] "Name"             "Last modified"    "Size"             "Description"     
#> [5] "Parent Directory"
entries <- html_elements(httpd, "pre a:not([href^='?'])")
entries <- entries[html_text(entries) != "Parent Directory"]
head(html_text(entries[grepl("/$", html_attr(entries, "href"))]))
#> [1] "beta/"     "binaries/" "contrib/"  "docs/"     "flood/"    "libapreq/"
```

## A very large page, and the limits

CRAN’s check summary, with one row per package and one column per check
flavour, is tens of megabytes of HTML: larger than the default
`max_input` of 16 MiB.

``` r

summary_page <- fetch(paste0(cran, "web/checks/check_summary_by_package.html"))
file.size(summary_page) / 2^20
#> [1] 54.23538
err <- tryCatch(html_read(summary_page), zuhtml_limit_error = function(e) e)
err$limit
#> [1] "max_input"
```

Limits are per call, so a trusted page can simply be given more room:

``` r

big <- html_limits(max_input = 128 * 2^20, max_memory = 4 * 2^30)
checks <- html_read(summary_page, limits = big)
html_info(checks)[c("nodes", "native_bytes", "parse_peak_bytes")]
#> $nodes
#> [1] 2652649
#> 
#> $native_bytes
#> [1] 171798620
#> 
#> $parse_peak_bytes
#> [1] 813997018
status <- html_tables(checks, limits = big)[[1]]
dim(status)
#> [1] 26309    17
names(status)[1:4]
#> [1] "Package"                               
#> [2] "Version"                               
#> [3] "r-devel\nLinux\nx86_64\n(Debian Clang)"
#> [4] "r-devel\nLinux\nx86_64\n(Debian GCC)"
```

The flavour names contain line breaks because the header cells do: they
are written `r-devel<br>Linux<br>...`, and cleaned text turns `<br>`
into `"\n"`. Replace them if single-line names suit better:

``` r

names(status) <- gsub("\n", " ", names(status))
names(status)[1:4]
#> [1] "Package"                             "Version"                            
#> [3] "r-devel Linux x86_64 (Debian Clang)" "r-devel Linux x86_64 (Debian GCC)"
table(status[[3]])[1:5]
#> 
#>       ERROR  FAIL  NOTE NOTE* 
#>   123    88     2  5106     5
```
