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

