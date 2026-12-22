## Submission of {rjd3jars} v0.0.7 - 2026-12-11

### R CMD check results

* checked on windows, mac, ubuntu

0 errors | 0 warnings | 0 note


## Submission of {rjd3jars} v0.0.6 - 2026-09-18

### Changes

### Added

* New spell check

### Changed

* Updated jdplus-main JARS from 3.8.1-SNAPSHOT to 3.9.0

### Fixed

* `get_java_version` identifies `1.8.XXX` as Java 8.


## Submission of {rjd3jars} v0.0.5 - 2026-07-07

### Changes

* Put the `packageStartupMessage()` call in a .onAttach() instead of a .onLoad() (related to [CRAN policy](https://cran.r-project.org/doc/manuals/r-release/R-exts.html#Load-hooks-1) and discussed [here](https://github.com/rjdverse/rjd3toolkit/discussions/170))


## Submission of {rjd3jars} v0.0.4 - 2026-07-03

### R CMD check results

* checked on windows, mac, ubuntu

0 errors | 0 warnings | 0 note

### Changes

* Maintainer will change for next version


## Submission of {rjd3jars} v0.0.3 - 2026-03-09

### Changes

* New JARS for protobuf


## Re-Submission - 2026-03-05

* I put .lycheeignore in .RbuildIgnore


## Submission of {rjd3jars} v0.0.2 - 2026-03-05

### Changes

* new submission with changing the use of `get_java_version()` (in the `current_java_version()` object, it's the Java version from the package building which is used and not the one of the user computer).

### R CMD check results

0 errors | 0 warnings | 1 note


## First submission

* This is a new release.
