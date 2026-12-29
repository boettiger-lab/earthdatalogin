# Replace https URLs with S3 URIs

**NOTE**: NASA EarthData accepts S3 requests only from compute inside
the AWS `us-west-2` region. Users are strongly encouraged to use the
https URL with
[`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
instead, which works from any machine, including machines inside
`us-west-2`, and does not require paying for AWS compute.

## Usage

``` r
edl_as_s3(href, prefix = "s3://")
```

## Arguments

- href:

  a https URL from an EarthData Cloud address

- prefix:

  the preferred s3 prefix, e.g. `s3://` (understood by gdalcubes), or
  `/vsis3`, for terra/stars/sf or other GDAL-based interfaces.

## Value

a URI with the protocol and domain name of `href` replaced by `prefix`

## Details

This function removes the protocol and domain name from the URL and adds
`prefix`. The result is correct only when the path of the https URL
begins with the name of the S3 bucket, as it does for LP DAAC data. For
some other collections, such as GPM IMERG from GES DISC, the bucket name
does not appear in the https URL and the resulting address is wrong. The
function does not check for this.

## See also

[`edl_netrc()`](https://boettiger-lab.github.io/earthdatalogin/reference/edl_netrc.md)
for https access from any machine

## Examples

``` r
href <- lpdacc_example_url()
edl_as_s3(href)
#> [1] "s3://lp-prod-protected/HLSL30.020/HLS.L30.T56JKT.2023246T235950.v2.0/HLS.L30.T56JKT.2023246T235950.v2.0.SAA.tif"
```
