# PROJ.4 - Cartographic Projections Library

## Download

The current development source is available from https://github.com/OSGeo/proj.4.git

The following files are available from the [proj ftp directory](ftp://ftp.remotesensing.org/proj) or [HTTP mirror](http://download.osgeo.org/proj/).

 * Source Code:
   * http://download.osgeo.org/proj/proj-4.9.1.tar.gz: Current source release.
 * Datum shift grids:
   * http://download.osgeo.org/proj/proj-datumgrid-1.5.zip: US, Canadian, French and New Zealand datum shift grids - unzip in the `nad` directory before configuring to add NAD27/NAD83 and NZGD49 datum conversion
   * [Swiss Grid](SwissGrid)
   * [Non-Free Grids](NonFreeGrids)
   * [Harn Grids](HarnGrids)
   * [HTDP Grids](HTDPGrids) - NAD83/WGS84 conversion grids based on NOAA/NGS HTDP Model.
   * [Geocentric Datum of Australia AGD66/AGD84](http://www.icsm.gov.au/gda/tech.html)
   * [Canadian NTv2 grid shift binary](http://geogratis.gc.ca/api/en/nrcan-rncan/ess-sst/b3534942-31ea-59cf-bcc3-f8dc4875081a.html) for NAD27 <=> NAD83.
   * [German BeTA2007 DHDN GK3 => ETRS89/UTM](http://crs.bkg.bund.de/crseu/crs/descrtrans/BeTA/de_dhdn2etrs_beta.php)
   * [Great Britain's OSTN02_NTv2: OSGB 1936 => ETRS89](http://www.ordnancesurvey.co.uk/business-and-government/help-and-support/navigation-technology/os-net/ostn02-ntv2-format.html)
   * [Austrian Grid](http://www.bev.gv.at/portal/page?_pageid=713,2204753&_dad=portal&_schema=PORTAL) for MGI
   * [Spanish grids](http://www.ign.es/ign/layoutIn/herramientas.do#DATUM) for ED50.
   * [Portuguese grids](http://www.fc.up.pt/pessoas/jagoncal/coordenadas/index.htm) for ED50, Lisbon 1890, Lisbon 1937 and Datum 73
   * [Brazilian grids](http://www.ibge.gov.br/home/geociencias/geodesia/param_transf/default_param_transf.shtm) for datums Corrego Alegre 1961, Corrego Alegre 1970-72, SAD69 and SAD69(96)
   * [South African grid](http://eepublishers.co.za/article/datum-transformations-using-the-ntv2-grid.html) (Cape to Hartebeesthoek94 or WGS84)
   * [Dutch grid](https://www.kadaster.nl/web/Themas/Registraties/Rijksdriehoeksmeting/Transformatie-van-coordinaten.htm Dutch grid) (Registration required before download)

 * Binaries:
   * [PostgreSQL RPM Repository](http://yum.postgresql.org): Up2date Proj (and other GIS) RPMs
   * http://download.osgeo.org/proj/proj446_win32_bin.zip: Prebuilt Win32 executables, DLL including NAD27 grid shift files
   * The [openSUSE Application:Geo Repository](http://download.opensuse.org/repositories/Application:/Geo/) offers current PROJ.4 RPMs for SuSe
   * [PROJ.4 in a Debian Package](http://packages.debian.org/proj)
   * [PROJ.4 as a pkgsrc package](http://pkgsrc.se/misc/proj pkgsrc package)
   * [PROJ.4 Ported to the Delphi (Borland C++) environment](http://www.triplexware.huckfinn.de/geogfix.html#proj)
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
 * [Projections List](http://www.remotesensing.org/geotiff/proj_list/ Projections List) page on the GeoTIFF site includes information on how to describe many common projections with PROJ.4 command arguments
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