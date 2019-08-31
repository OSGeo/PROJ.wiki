See the guidelines for the provenance review here: https://wiki.osgeo.org/wiki/Code_Provenance_Review

# Project History

_Summarise the history of the source code, including discussion about code ownership and license over time._

# Libraries

List or reference a table of included libraries and/or components. Include:
* Library Name
* License
* Whether the library licence is compatible with the project
* Whether the library is compiled into the project's releases, or required as an external dependancy
* Whether the library is included in the project's code repository
* Issue? (link if issue if one exists)
* Ok? (Yes/No/Black - implies not checked yet)
* Comment(s)

| Library       | License       | Compatible? | Included in core? | Issue(s)? | OK? | Comments |
|---------------|---------------|-------------|-------------------|-----------|-----|----------|
| SQLite        | Public Domain | Yes         | No                |           | Yes |          |
| nlohmann/json | MIT           | Yes         | Yes               |           | Yes |          |
| lrucache11    | BSD           | Yes         | Yes               |           | Yes | License and author is attributed in the [relevant source file](https://github.com/OSGeo/PROJ/blob/master/include/proj/internal/lru_cache.hpp) |

# Source Files

List of source files, including code, documentation and data, including:
* File name
* License
* Copyright Holder (if known)
* License header included?
* Issue? (link if issue if one exists)
* Ok? (Yes/No/Black implies not checked yet)
* Comment(s)

| File                         | License      | Copyright holder                | Licensed? | Issue(s)? | OK? | Comments |
|------------------------------|--------------|---------------------------------|-----------|-----------|-----|----------|
|                              |              |                                 |           |           |     |          |
|                              |              |                                 |           |           |     |          |
|                              |              |                                 |           |           |     |          |

# Copyright Holders

List or reference all copyright holders of the project's source files. These are all the people that would need to be contacted if the license of the project is to be changed. List:

* Organisation or person
* Contact details for Organisation or person
* Issue? (link if issue if one exists)
* Comments

| Copyright Holder | Contact details         | Issue? | Comments |
|------------------|-------------------------|--------|----------|
|                  |                         |        |          |
|                  |                         |        |          |
|                  |                         |        |          |

# Committers

List or reference a table of committers, including:
* Committer name
* Commit username in code repository
* Committer's employer(s) (if applicable)
* Committer (or employer) has signed contribution agreement? (yes/no)


| Committer       | Username       | Affiliation       | Contribution Agreement Signed? | OK? |
|-----------------|----------------|-------------------|--------------------------------|-----|
| Frank Warmerdam | warmerdam      |                   |                                |     |
| Even Rouault    | rouault        | Spatialys         |                                |     |
| Kristian Evers  | kbevers        | SDFE              |                                |     |
| Thomas Knudsen  | busstoptaktik  | SDFE              |                                |     |
| Howard Butler   | hobo           | Hobu Inc          |                                |     |
| Mike Taves      | mwtoews        | GNS Science       |                                |     |
| Kurt Schwehr    | schwehr        | Google            |                                |     |
| Charles Karney  | cffk           |                   |                                |     |



# Further Issues

List or reference a list of any outstanding issues not already listed above. Typically link to issues in project's issue tracker.