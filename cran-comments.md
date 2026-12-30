## Test environments
Tests were run using rhub::rhub_check() on GitHub

* linux: R-* on ubuntu-latest
* macos-arm64: R-* on macos-latest
* windows: R-* on windows-latest


Local test: R version 4.6.2 (2026-10-29) on Windows

## R CMD check results
There were no ERRORs or WARNINGs 

NOTES
This is update release 2.4.3.  It fixes an issue with incorret paths to Quarto
documents under Quarto version >= 1.10 and removes the GitHub PAT from the
output (if present)

## Reverse Dependency Checks
From devtools::revdep()

character(0)
