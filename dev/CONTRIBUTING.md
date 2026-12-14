# Contributing to rprojroot

This outlines how to propose a change to rprojroot.

## Fixing typos

You can fix typos, spelling mistakes, or grammatical errors in the
documentation directly using the GitHub web interface, as long as the
changes are made in the *source* file. This generally means you’ll need
to edit [roxygen2
comments](https://roxygen2.r-lib.org/articles/roxygen2.html) in an `.R`,
not an `.Rd` file. You can find the `.R` file that generates the `.Rd`
by reading the comment in the first line.

## Bigger changes

If you want to make a bigger change, it’s a good idea to first file an
issue and make sure someone from the team agrees that it’s needed. If
you’ve found a bug, please file an issue that illustrates the bug with a
minimal [reprex](https://www.tidyverse.org/help/#reprex) (this will also
help you write a unit test, if needed). Bugs and feature requests go to
<https://github.com/r-lib/rprojroot/issues>. See our guide on [how to
create a great issue](https://code-review.tidyverse.org/issues/) for
more advice.

### Pull request process

- Fork the package and clone onto your computer. If you haven’t done
  this before, we recommend using
  `usethis::create_from_github("r-lib/rprojroot", fork = TRUE)`.

- Install all development dependencies with
  `devtools::install_dev_deps()`, and then make sure the package passes
  R CMD check by running `devtools::check()`. If R CMD check doesn’t
  pass cleanly, it’s a good idea to ask for help before continuing.

- Create a Git branch for your pull request (PR). We recommend using
  `usethis::pr_init("brief-description-of-change")`.

- Make your changes, commit to git, and then create a PR by running
  [`usethis::pr_push()`](https://usethis.r-lib.org/reference/pull-requests.html),
  and following the prompts in your browser. The title of your PR should
  briefly describe the change. The body of your PR should contain
  `Fixes #issue-number`, where the number is an issue of
  r-lib/rprojroot, the repository the pull request is sent to.

- Do not edit `NEWS.md`: it is generated, as its first line says.

### Code style

- Follow the tidyverse [style guide](https://style.tidyverse.org) and
  the style of the surrounding code, and please don’t restyle code that
  has nothing to do with your PR.

- Documentation is written with
  [roxygen2](https://cran.r-project.org/package=roxygen2), using
  [Markdown
  syntax](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd-formatting.html).
  The `.Rd` files in `man/` and `NAMESPACE` are generated: edit the
  roxygen comments in `R/` and run `devtools::document()`.

### Running tests and updating snapshots

We use [testthat](https://cran.r-project.org/package=testthat) for unit
tests, including snapshot tests in `tests/testthat/_snaps/`. Run all
tests with `devtools::test()`, or a single file with
`devtools::test(filter = "root")`. To update a snapshot after an
intended change, run `devtools::test()` and review the result with
[`testthat::snapshot_review()`](https://testthat.r-lib.org/reference/snapshot_accept.html),
or accept it with
[`testthat::snapshot_accept()`](https://testthat.r-lib.org/reference/snapshot_accept.html).
Always check `git diff tests/testthat/_snaps/` before committing.

Optionally, test the installed package, as users would see it:

``` r

devtools::install()
testthat::test_local(load_package = "none")
```

## Code of conduct

Please note that this project is released with a [Contributor Code of
Conduct](https://rprojroot.r-lib.org/dev/CODE_OF_CONDUCT.md). By
contributing you agree to abide by its terms.
