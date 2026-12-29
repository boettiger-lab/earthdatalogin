# Changelog

## earthdatalogin (development version)

### Minor improvements and fixes

- [`edl_extract_urls()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_extract_urls.md)
  (and `edl_search(parse_results = TRUE)`) now return the data URLs of
  granules whose links have no title, such as ATL06 version 7 and
  VJ102IMG. Previously these searches returned no URLs. Links that a
  granule inherits from its collection are skipped, and checksum files
  such as `*.sha256` are no longer returned
  ([\#45](https://github.com/boettiger-lab/earthdatalogin/issues/45),
  [\#46](https://github.com/boettiger-lab/earthdatalogin/issues/46),
  [@rupesh2](https://github.com/rupesh2)).

- The examples for
  [`edl_search()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_search.md)
  and
  [`edl_extract_urls()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_extract_urls.md)
  now use `parse_results`. They used `parse_urls`, which is not an
  argument and which CMR rejects.

- The documentation of
  [`edl_as_s3()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_as_s3.md)
  now explains that NASA’s S3 addresses work only inside AWS
  `us-west-2`, that https access works from any machine, and that the
  function gives a wrong address when the bucket name is not part of the
  https URL
  ([\#47](https://github.com/boettiger-lab/earthdatalogin/issues/47)).

## earthdatalogin 0.0.7

CRAN release: 2026-12-19

### Breaking changes

- [`edl_search()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_search.md)
  now includes the whole end day when the end of `temporal` is a date
  with no time. A date-only end becomes `T23:59:59Z` and a date-only
  start becomes `T00:00:00Z`. Previously CMR read both as midnight, so
  `c("2025-07-01", "2025-07-01")` returned no granules and every
  date-only range left out its last day. `Date` and `POSIXct` values are
  accepted, `POSIXct` values are converted to UTC, and strings that
  already have a time are passed to CMR unchanged. `NA`, `"NA"` or `""`
  leave that end of the range open
  ([\#42](https://github.com/boettiger-lab/earthdatalogin/issues/42),
  [\#43](https://github.com/boettiger-lab/earthdatalogin/issues/43),
  [@rupesh2](https://github.com/rupesh2)).

### Minor improvements and fixes

- [`edl_search()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_search.md)
  can now search by `doi`. CMR’s granule search rejects `doi`, so
  [`edl_search()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_search.md)
  now looks up the DOI’s collection concept id and searches granules by
  that
  ([\#40](https://github.com/boettiger-lab/earthdatalogin/issues/40),
  [\#41](https://github.com/boettiger-lab/earthdatalogin/issues/41),
  [@rupesh2](https://github.com/rupesh2)).

## earthdatalogin 0.0.6

CRAN release: 2026-11-18

### Breaking changes

- `earthdatalogin` no longer supplies shared default credentials. The
  shared account has expired, and NASA asks that each user log in with
  their own Earthdata Login account. Credentials now come from the
  `username` and `password` arguments, the `EARTHDATA_USER` and
  `EARTHDATA_PASSWORD` environment variables, or the
  `urs.earthdata.nasa.gov` entry in `~/.netrc`. If none of these
  provides credentials, functions that need them stop with an error
  explaining how to register. The package no longer downloads
  `inst/.Renviron` from GitHub or falls back to hard-coded credentials.

- [`edl_search()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_search.md)
  searches CMR anonymously when no credentials are available, since CMR
  search does not require a login.

### New features

- New
  [`edl_netrc_check()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc_check.md)
  verifies the credentials stored in a netrc file against Earthdata
  Login.
  [`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
  now runs this check and warns if the credentials are missing,
  rejected, or cannot be verified. It returns `TRUE` if they were
  accepted, `FALSE` if they are missing or rejected, and `NA` if they
  could not be verified, all invisibly. Use `check = FALSE` to skip the
  request
  ([\#30](https://github.com/boettiger-lab/earthdatalogin/issues/30),
  [\#31](https://github.com/boettiger-lab/earthdatalogin/issues/31),
  [@rupesh2](https://github.com/rupesh2)).

### Minor improvements and fixes

- Requests to the Earthdata Login API
  ([`edl_set_token()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_set_token.md),
  [`edl_revoke_token()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_revoke_token.md)
  and
  [`edl_netrc_check()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc_check.md))
  retry brief connection failures and server errors up to three times.
  They never retry 4xx responses such as a 401 for bad credentials,
  which could lock the account.

- The deprecated
  [`collections_fetch()`](https://boettiger-lab.github.io/earthdatalogin/reference/collections_fetch.md)
  warns once instead of once per page.

- [`edl_download()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_download.md)
  now stops with an error when the server returns an HTTP error, and
  removes the partial file. Previously the `"httr"` method saved the
  server’s error page to `dest` without complaint, and the `"curl"`
  method did the same. The `"httr"` method also retries brief connection
  failures and server errors up to three times.

- [`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
  no longer writes to `~/.netrc` unless GDAL is older than 3.7, which
  cannot read a netrc file from any other location. Even then it links
  its own netrc there for the session only when `~/.netrc` does not
  exist, and it never appends to an existing `~/.netrc`.

## earthdatalogin 0.0.5

CRAN release: 2026-06-19

- [`edl_download()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_download.md),
  [`edl_search()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_search.md),
  and
  [`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
  no longer overwrite stored credentials. Previously, calling these
  without arguments rewrote the `.netrc` file with the bundled default
  credentials, clobbering credentials a user had already set and causing
  401 errors. Now the netrc is only (re)written when credentials are
  supplied explicitly or when no earthdata netrc exists yet
  ([\#27](https://github.com/boettiger-lab/earthdatalogin/issues/27),
  [\#13](https://github.com/boettiger-lab/earthdatalogin/issues/13)).

- [`edl_extract_urls()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_extract_urls.md)
  (and `edl_search(parse_results = TRUE)`) now handle granules with
  multiple data assets, e.g. one GeoTIFF per band. Previously these
  failed with “Result must be length 1”
  ([\#15](https://github.com/boettiger-lab/earthdatalogin/issues/15)).

- [`collections_fetch()`](https://boettiger-lab.github.io/earthdatalogin/reference/collections_fetch.md)
  is deprecated in favor of
  [`rstac::collections_fetch()`](https://brazil-data-cube.github.io/rstac/reference/collections_functions.html),
  which now provides this functionality upstream
  ([\#17](https://github.com/boettiger-lab/earthdatalogin/issues/17)).

## earthdatalogin 0.0.4

CRAN release: 2026-06-12

- Tests no longer attempt network access on CRAN. The `netcdf access`
  test now skips on CRAN and when offline, and the
  [`get_nasa_stac_url()`](https://boettiger-lab.github.io/earthdatalogin/reference/get_nasa_stac_url.md)
  error-path test is mocked so it runs without network access. This
  resolves the CRAN check errors introduced when the protected NetCDF
  download ran on CRAN machines.

## earthdatalogin 0.0.3

CRAN release: 2025-07-11

- Bugfix for edl_s3_token()
  ([\#21](https://github.com/boettiger-lab/earthdatalogin/issues/21)),
  which now requires cookies

- Adds support for listing NASA STAC catalogs with
  [`list_nasa_stacs()`](https://boettiger-lab.github.io/earthdatalogin/reference/list_nasa_stacs.md)
  and retrieving specific catalog URLs with
  [`get_nasa_stac_url()`](https://boettiger-lab.github.io/earthdatalogin/reference/get_nasa_stac_url.md)
  ([\#19](https://github.com/boettiger-lab/earthdatalogin/issues/19)).

- adds experimental support for CMR search with
  [`edl_search()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_search.md).
  Does not support all use cases, STAC-based search is still
  recommended.

- Adds
  [`collections_fetch()`](https://boettiger-lab.github.io/earthdatalogin/reference/collections_fetch.md)
  for working with the results of a
  [`collections()`](https://brazil-data-cube.github.io/rstac/reference/collections.html)
  query using the [rstac](https://brazil-data-cube.github.io/rstac/)
  package. The NASA STAC API by default only return 10 collections for a
  given catalogue; this function allows you to retrieve them all
  ([\#11](https://github.com/boettiger-lab/earthdatalogin/issues/11)).

- Adds
  [`edl_stac_urls()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_stac_urls.md)
  for retrieving urls from an `rstac` items list.

- bugfix for default_auth() behavior if credentials are not supplied.

## earthdatalogin 0.0.2

CRAN release: 2023-12-15

- Adds support for netrc-based authentication.
  [`edl_set_token()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_set_token.md)
  works only outside of `us-west-2`,
  [`edl_s3_token()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_s3_token.md)
  works only inside `us-west-2`, netrc works anywhere. Additionally,
  netrc-based auth does not to be deactivated when accessing
  non-earthdatalogin URLs.

  - [`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
    sets up netrc-based access.
  - [`edl_unset_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_unset_netrc.md)
    reverses this, but should rarely be needed.

  Using other authentication methods in interactive mode will now prompt
  users to switch to
  [`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
  as the default.
  [`edl_download()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_download.md)
  will also use netrc auth by default for greater portability.

- [`gdal_cloud_config()`](https://boettiger-lab.github.io/earthdatalogin/reference/gdal_cloud_config.md)
  sets recommended settings for GDAL cloud configuration, see
  <https://gdalcubes.github.io/source/concepts/config.html#recommended-settings-for-cloud-access>.
  By default,
  [`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
  will automatically configure this as well.

- Because the `gdalcubes` package does not read environmental variables
  set by
  [`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
  and other authentication methods, a new helper function,
  [`with_gdalcubes()`](https://boettiger-lab.github.io/earthdatalogin/reference/with_gdalcubes.md)
  will set the gdal configuration for the gdalcubes package.

- Documentation is also updated.

## earthdatalogin 0.0.1

CRAN release: 2023-11-16

- Initial CRAN submission.
