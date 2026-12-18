## Submission

This release fixes two problems in `edl_search()`, both reported and fixed by
a user. A date-only end of the `temporal` range now covers that whole day;
before, a range such as `c("2025-07-01", "2025-07-01")` returned nothing,
because the search service read both ends as midnight. Searching by `doi` now
works: the function looks up the collection for the DOI and searches its
granules, since the granule search does not accept a DOI.

The first fix changes the results of existing date-only searches, so it is
listed as a breaking change in NEWS.md.

Tests and examples that need the network or credentials are skipped on CRAN.

## Test environments

* Local Ubuntu 26.04, R 4.6.2
* GitHub Actions: Ubuntu with R devel, release and oldrel-1; macOS and
  Windows with R release

## R CMD check results

0 errors | 0 warnings | 0 notes

## Reverse dependencies

There are no reverse dependencies on CRAN.
