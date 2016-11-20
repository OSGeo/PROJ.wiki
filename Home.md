# PROJ.4 - Cartographic Projections Library


***
This wiki is not actively maintained. We are in the process of moving all documentation to [proj4.org](http://proj4.org/). This wiki and [https://trac.osgeo.org/proj/](trac.osgeo.org/proj) will stay online until the transition phase is over. Once everything is moved to [proj4.org] the old documenation will be removed.
***

Travis: [![Build Status](https://travis-ci.org/OSGeo/proj.4.svg?branch=master)](https://travis-ci.org/OSGeo/proj.4)
AppVeyor: [![Build status](https://ci.appveyor.com/api/projects/status/584j49uguwoo5evi?svg=true)](https://ci.appveyor.com/project/OSGeo/proj-4)
Coverage: [![Coverage Status](https://coveralls.io/repos/OSGeo/proj.4/badge.svg?branch=master)](https://coveralls.io/r/OSGeo/proj.4?branch=master)

## Download

The current development source is available from https://github.com/OSGeo/proj.4.git

The following files are available from [HTTP mirror](http://download.osgeo.org/proj/).

 * Source Code:
   * http://download.osgeo.org/proj/proj-4.9.3.tar.gz: Current source release.
 * Datum shift grids:
   * http://download.osgeo.org/proj/proj-datumgrid-1.5.zip: US, Canadian, French and New Zealand datum shift grids - unzip in the `nad` directory before configuring to add NAD27/NAD83 and NZGD49 datum conversion
   * [Swiss Grid](SwissGrid)
   * [Non-Free Grids](NonFreeGrids)
   * [Harn Grids](HarnGrids)
   * [HTDP Grids](HTDPGrids) - NAD83/WGS84 conversion grids based on NOAA/NGS HTDP Model.
   * [Geocentric Datum of Australia AGD66/AGD84](http://www.icsm.gov.au/gda/tech.html)
   * [Canadian NTv2 grid shift binary](http://open.canada.ca/data/en/dataset/b3534942-31ea-59cf-bcc3-f8dc4875081a) for NAD27 <=> NAD83.
   * [German BeTA2007 DHDN GK3 => ETRS89/UTM](http://crs.bkg.bund.de/crseu/crs/descrtrans/BeTA/de_dhdn2etrs_beta.php)
   * [Great Britain's OSTN02_NTv2: OSGB 1936 => ETRS89](http://www.ordnancesurvey.co.uk/business-and-government/help-and-support/navigation-technology/os-net/ostn02-ntv2-format.html)
   * [Austrian Grid](http://www.bev.gv.at/portal/page?_pageid=713,2204753&_dad=portal&_schema=PORTAL) for MGI
   * [Spanish grids](http://www.ign.es/ign/layoutIn/herramientas.do#DATUM) for ED50.
   * [Portuguese grids](http://www.fc.up.pt/pessoas/jagoncal/coordenadas/index.htm) for ED50, Lisbon 1890, Lisbon 1937 and Datum 73
   * [Brazilian grids](http://www.ibge.gov.br/home/geociencias/geodesia/param_transf/default_param_transf.shtm) for datums Corrego Alegre 1961, Corrego Alegre 1970-72, SAD69 and SAD69(96)
   * [South African grid](http://eepublishers.co.za/article/datum-transformations-using-the-ntv2-grid.html) (Cape to Hartebeesthoek94 or WGS84)
   * [Dutch grid](https://www.kadaster.nl/transformatie-van-coordinaten) (Registration required before download)
   * [Hungarian grid](https://github.com/OSGeoLabBp/eov2etrs/) ETRS89 - HD72/EOV (epsg:23700), both horizontal and elevation grids

 * Binaries:
   * [PostgreSQL RPM Repository](http://yum.postgresql.org): Up2date Proj (and other GIS) RPMs
   * http://download.osgeo.org/proj/proj446_win32_bin.zip: Prebuilt Win32 executables, DLL including NAD27 grid shift files
   * The [openSUSE Application:Geo Repository](http://download.opensuse.org/repositories/Application:/Geo/) offers current PROJ.4 RPMs for SuSe
   * [PROJ.4 in a Debian Package](http://packages.debian.org/proj)
   * [PROJ.4 as a pkgsrc package](http://pkgsrc.se/misc/proj pkgsrc package)
   * [PROJ.4 Ported to the Delphi (Borland C++) environment](http://www.triplexware.huckfinn.de/geogfix.html#proj)
   * [MS4W](http://ms4w.com): includes win32 Proj executables
 * Legacy:
   * ftp://ftp.remotesensing.org/proj/from_kai/PROJ.4.3.3.tar.gz: The last PROJ 4.3 release produced by Gerald Evenden (classic PROJ.4)
   * ftp://ftp.remotesensing.org/proj/from_kai/: A snapshot of everything on the kai.er.usgs.gov/pub/PROJ.4 directory as of March/2000

## Documentation

 * ftp://ftp.remotesensing.org/proj/OF90-284.pdf (2.7MB): The main users manual for PROJ; however, this dates from PROJ.3 - the addendums ftp://ftp.remotesensing.org/proj/proj.4.3.pdf, ftp://ftp.remotesensing.org/proj/proj.4.3.I2.pdf (2MB), and ftp://ftp.remotesensing.org/proj/swiss.pdf (78KB)] contain important additional information
 * [proj](ManProj), [cs2cs](Mancs2cs), and [geod](Mangeod) man pages
 * [ProjAPI Reference](ProjAPI) and [source](https://github.com/OSGeo/proj.4)
 * [Frequently Asked Questions and Answers](FAQ)
 * [General Parameter Notes](GenParms)
 * [Projections List](ProjectionsList) in the Wiki for a few, particularly new, projections
 * [Projections List](http://www.remotesensing.org/geotiff/proj_list/) page on the GeoTIFF site includes information on how to describe many common projections with PROJ.4 command arguments
 * [VerticalDatums](VerticalDatums) - working notes on the project to support vertical datums in PROJ.4
 * [Gerald Evenden's libproj](http://home.comcast.net/~gevenden56/proj/): includes some updates and documentation for his slimmed down libproj

## Mailing List

A mailing list is available for users and developers of PROJ.4 as well as for discussion of general cartographic projections related issues.  Subscription, unsubscription and a web archive can be found at http://lists.maptools.org/mailman/listinfo/proj.
The PROJ.4 mailing list is also available by NNTP at news://news.gmane.org/gmane.comp.gis.proj-4.devel and via HTML at http://news.gmane.org/gmane.comp.gis.proj-4.devel.

## Bug Tracking

 * [Submit a new bug report](https://github.com/OSGeo/proj.4/issues/new)
 * [List Open Bugs](https://github.com/OSGeo/proj.4/issues)
 * [List Open Enhancement Requests](https://github.com/OSGeo/proj.4/issues?q=is%3Aopen+is%3Aissue+label%3Aenhancement)

## Plans

PROJ.4 is in active use by [GRASS GIS](http://grass.osgeo.org), [MapServer](http://mapserver.org), [PostGIS](http://www.postgis.org), [Thuban](http://thuban.intevation.org), [OGDI](http://ogdi.sourceforge.net), [Mapnik](http://mapnik.org), [TopoCad](http://c.panel.free.fr/topocad/), [GDAL/OGR](http://www.gdal.org) as well as various other projects.

Since work started on the PROJ.4.4.x series of releases, various bug fixes have been incorporated, and the build system has been overhauled to use autoconf/libtool.  Support has also been added for 3 and 7 parameter datum shifts, the `PJ*` structure now also carries datum information and `PJ*` can be considered a full coordinate system (geographic coordinate systems are also now supported with the `+proj=latlong` pseudo-projection).  The new `cs2cs` program performs a similar function to the `proj` program, but transforming from any one coordinate system to another.  The new `pj_transform()` is used to access the extended coordinate system to coordinate system transformation with datum shifting.  Work is underway to improve ThreadSafety.

A mapping file (`epsg`) has also been introduced mapping most [EPSG](http://www.epsg.org) coordinate systems to PROJ.4 format.

As of May 2008 PROJ.4 has become part of the [MetaCRS](http://wiki.osgeo.org/wiki/MetaCRS) project, a confederation of coordinate systems related projects and it is hoped MetaCRS will enter incubation as an [OSGeo](http://www.osgeo.org) project.

Future plans for PROJ.4 will hopefully include better online documentation, refinement of datum shifting support and extension of the external programming API for greater convenience in handling coordinate systems from applications.

If you are a user of PROJ.4, and/or are interested in contributing please drop me a line and join the mailing list.

## License

PROJ.4 has been placed under an MIT license.  I believe this to
be as close as possible to public domain while satisfying those who say that
a copyright notice is required in some countries.  The COPYING file read as
follows:

All source, data files and other contents of the PROJ.4 package are 
available under the following terms.  Note that the PROJ 4.3 and earlier
was "public domain" as is common with US government work, but apparently
this is not a well defined legal term in many countries.  I am placing 
everything under the following MIT style license because I believe it is
effectively the same as public domain, allowing anyone to use the code as
they wish, including making proprietary derivatives. 

Though I have put my own name as copyright holder, I don't mean to imply
I did the work.  Essentially all work was done by Gerald Evenden. 

```
 Copyright (c) 2000, Frank Warmerdam

 Permission is hereby granted, free of charge, to any person obtaining a
 copy of this software and associated documentation files (the "Software"),
 to deal in the Software without restriction, including without limitation
 the rights to use, copy, modify, merge, publish, distribute, sublicense,
 and/or sell copies of the Software, and to permit persons to whom the
 Software is furnished to do so, subject to the following conditions:

 The above copyright notice and this permission notice shall be included
 in all copies or substantial portions of the Software.

 THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL
 THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
 DEALINGS IN THE SOFTWARE.
```

## Related Resources

### Documentation
 * [[GeodesicCalculations]]
 * [Snyder, 1987: Map projections; a working manual](http://pubs.er.usgs.gov/usgspubs/pp/pp1395)
 * [Grids & Datums](http://www.asprs.org/resources/GRIDS/): Clifford J. Mugnier's columns in PE&RS
 * [MapRef](http://www.mapref.org): Assorted general information on projections, and related topics
 * [NGA Publications on Geodesy](http://earth-info.nga.mil/GandG/publications/index.html)
 * [Map projections](http://www.progonos.com/furuti/MapProj/CartIndex/cartIndex.html): An introduction to cartography emphasizing map projections: their properties, applications and basic mathematics
 * [Paul B. Anderson's Map Projections Site](http://www.galleryofmapprojections.com/)
 * [Troy Brant's site](http://troybrant.net/blog/2010/01/mkmapview-and-zoom-levels-a-visual-guide/) about Google Mercator, and tiling scheme

###Language bindings

 * [PROJ.4 VB Wrappers](http://ftp.dfg.ca.gov/Public/BDB/Tools/proj4/proj_api.zip) from Eric G. Miller.
 * [fProj4](http://sourceforge.net/projects/mysqlscientific/files/fPROJ4/) - bindings for proj.4 in MySQL
 * [proj4rb](http://proj4rb.rubyforge.org) - bindings for proj4 in ruby ('proj4rb' gem)
 * [pyproj](http://pypi.python.org/pypi/pyproj) - Python interface (wrapper) for proj4
 * [proj4tcl](http://wiki.tcl.tk/41270) - bindings for proj4 in tcl (critcl source)
 * [proj.xll](https://github.com/jbuonagurio/proj.xll) - Excel add-in for proj.4 map projections

### Other projections libraries/software

 * [PROJ4JS](http://www.proj4js.org) - Javascript projections implementation
 * [PROJ4PHP](https://github.com/proj4php/proj4php) - PHP projections implementation
 * [GMT](http://gmt.soest.hawaii.edu) - Generic Mapping Tools, includes reprojection services
 * [GCTPC](http://edc.usgs.gov/pub/software/gctpc): The other widely used projection package from the USGS
 * [Geotrans](http://earth-info.nga.mil/GandG/geotrans): a projections and datum shift program from NIMA/NGA
 * [GeographicLib](http://geographiclib.sourceforge.net): C++ class for projection, geodesic and geoid calculations by Charles Karney
 * [JHLabs Java Map Projection Library](http://www.jhlabs.com/java/maps/proj/): Loosely derived from PROJ.4 with similar syntax
 * [GeoTools](http://geotools.org/): GeoTools is a Java GIS library that includes sophisticated projections support
 * [PCTrans](http://www.defensie.nl/english/navy/hydrographic_service/nautical_applications/pctrans): A Projection/Datum converter for Windows from the Dutch Navy, with most worldwide datums