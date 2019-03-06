This page tracks the PROJ API status of downstream projects. With `projects.h` removed
from PROJ in version 6 and `proj_api.h` scheduled for removal in version 7 it is
important to have an overview of projects that are still depending on deprecated
APIs.

| Project name  | `projects.h`      | `proj_api.h`      | `proj.h`      | Comments |
| ------------- | ----------------- | ----------------- | ------------- | -------- |
| GDAL          | Removed           | Removed           | Adopted	| 	   |
| PostGIS       | Removed           | Removed           | Adopted       | as of PostGIS 3.0 |
| R: rgdal, sf  | Removed (parts copied) | Still using  | Not yet       | We're aware of it; @edzer, @rsbivand |
| Cartopy       | Unused            | Still using       | Not yet       | [SciTools/cartopy#1252](https://github.com/SciTools/cartopy/pull/1252) |