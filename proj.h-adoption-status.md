This page tracks the PROJ API status of downstream projects. With `projects.h` removed
from PROJ in version 6 and `proj_api.h` scheduled for removal in version 7 it is
important to have an overview of projects that are still depending on deprecated
APIs.  Because packaging systems and most users use releases, but fixes are made in the development version, cells contain two values.  The first is for the most recent formal release, and the second for the tip of master/trunk.

| Project name            | `projects.h`           | `proj_api.h`          | `proj.h`          | Comments |
| ----------------------- | ---------------------- | --------------------- | ----------------- | -------- |
| Cartopy                 | Unused                 | Removed               | Adopted           | [Upstream issue about PROJ 5.0.0 support](https://github.com/SciTools/cartopy/issues/1140)<br/>[PR: SciTools/cartopy#1808](https://github.com/SciTools/cartopy/pull/1808)  |
| CDO                     | Removed                | Still used            | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://code.mpimet.mpg.de/issues/8988)<br/>CDO 1.9.8 supports proj.h |
| GDAL                    | Unused                 | Removed               | Adopted           | PROJ 5 support in GDAL 2.4.<br/>PROJ 6 API use for GDAL 3.0 (May 2019) |
| Geo::Proj4              | Still used             | Still used            | Not yet           | [Upstream issue about PROJ 5.0.0 support](https://github.com/markov2/perl5-Geo-Proj4/issues/1) |
| gpx2shp                 | Still used             | Not yet               | Not yet           | Last upstream release on 2014-03-02 |
| gnudatalanguage         | Unused                 | Still used            | Adopted           | [Upstream issue about PROJ 8.0.0 support](https://github.com/gnudatalanguage/gdl/issues/893)<br/>1.0.0 has support for proj.h
| GRASS GIS               | Unused                 | Used only with PROJ 4 | Adopted           | PROJ 5 support in GRASS 7.6,<br/>[PROJ 6 API use for GRASS 7.8+](https://github.com/OSGeo/grass/pull/1240) |
| IFrIT                   | Still used             | Still used            | Not yet           | Uses PROJ via VTK |
| LAMMPS                  | Still used             | Still used            | Not yet           | Uses PROJ via VTK |
| libgeotiff              | Unused                 | Removed               | Adopted           | 1.5.0 first version to use proj.h |
| libosmium               | Unused                 | Still used            | Not yet           | [Upstream issue about PROJ 6.0.0](https://github.com/osmcode/libosmium/issues/277) |
| libspatialite           | Unused                 | Still used            | Adopted           | Last upstream release on 2015-09-07<br/>[Upstream issue about PROJ 6.0.0 support](https://www.gaia-gis.it/fossil/libspatialite/info/6eabdf0e6d3520a7)<br/>5.0.0-rc1 has support for proj.h |
| Magics                  | Unused                 | Unused (was < 4.3)    | Used (since 4.3)  | [Upstream issue about PROJ 6.0.0 support](https://jira.ecmwf.int/browse/SUP-2809) |
| Mapnik                  | Unused                 | Still used            | Not yet / Adopted | [Upstream issue about PROJ 6.0.0 support](https://github.com/mapnik/mapnik/issues/4036)
| MapServer               | Unused                 | Still used            | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://github.com/mapserver/mapserver/issues/5766)<br/>7.6.0 supports proj.h |
| Merkaartor              | Unused                 | Still used            | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://github.com/openstreetmap/merkaartor/issues/193)<br/>0.19.0 has support for proj.h. |
| Metview                 | Unused                 | Unused (was < 5.8)           | Used (since 5.8)           | [Upstream issue about PROJ 6.0.0 support](https://jira.ecmwf.int/browse/SUP-2809) |
| MS4W               | Unused                 | Still used     | Not yet    | [Upstream issue about PROJ 6.0.0 support](https://ms4w.com/trac/ticket/198) |
| NCL                     | Unused                 | Still used            | Not yet           | [Upstream issue about PROJ 6.0.0 support](https://github.com/NCAR/ncl/issues/88) |
| node-mapnik             | Unused                 | Still used            | Not yet           | Uses PROJ via Mapnik |
| octproj                 | Unused                 | Unused                | Adopted           | [GNU Octave package](https://octave.sourceforge.io/octproj/)<br/>[Upstream issue about PROJ 6.0.0 support](https://savannah.gnu.org/bugs/index.php?56039)<br/>2.0.0 supports proj.h |
| OGDI                    | Removed                | Unused                | N/A               | PROJ dependency removed in OGDI 4.0.0 |
| OpenOrienteering Mapper | Unused                 | Still used            | Adopted           | v0.9.0 supports proj.h<br/>[Upstream issue about PROJ 6.0.0 support](https://github.com/OpenOrienteering/mapper/issues/1214)<br/>[PR #1218 - Use PROJ 5.1 API](https://github.com/OpenOrienteering/mapper/pull/1218) |
| osm2pgsql               | Unused                 | Still used            | Adopted           | Uses PROJ via libosmium<br/>[Upstream issue about PROJ 6.0.0 support](https://github.com/openstreetmap/osm2pgsql/issues/922) ([adopted through PR 1331](https://github.com/openstreetmap/osm2pgsql/pull/1331))|
| PDL                     | Unused                 | Unused                | Adopted           | [Upstream issue about PROJ 5.0.0 support](https://github.com/PDLPorters/pdl/issues/230)<br/>2.064 adds support for proj.h |
| PostGIS                 | Removed                | Still used            | Adopted           | 2.5.2 is using proj_api.h<br/>3.0.0 supports proj.h in addition to proj_api.h |
| pyproj                  | Unused                 | Removed               | Adopted           | Version 2.0.0 supports & requires PROJ 6 |
| pyspatialite            | Unused                 | Still used            | Not yet           | Uses PROJ via libspatialite |
| python-mapnik           | Unused                 | Still used            | Not yet           | Uses PROJ via Mapnik |
| QGIS                    | Unused                 | Removed               | Adopted           | 3.4.x partially supports proj.h<br/>3.8.x fully supports proj.h |
| QMapShack               | Unused                 | Unused                | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://bitbucket.org/maproom/qmapshack/issues/438)<br/>[Upstream issue about PROJ 8.0.0 support](https://github.com/Maproom/qmapshack/issues/333)<br/>1.16.0 has support for proj.h |
| R: lwgeom               | Unused                 | Still used            | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://github.com/r-spatial/lwgeom/issues/42)<br/>Fixed on GitHub, not yet on CRAN<br/>0.2-0 is now on CRAN, which uses proj.h when found, and no longer needs the proj_api.h compatibility flag. |
| R: rgdal                | Removed (parts copied) | Still used            | Adopted           | On CRAN for 1.5-*, source and CRAN Windows and MacOS binaries; @edzer, @rsbivand |
| R: sf                   | Removed (parts copied) | Still used            | Adopted           | 0.7-4 supports proj.h |
| SAGA                    | Still used             | Not yet               | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://sourceforge.net/p/saga-gis/bugs/271/)<br/>7.3.0 supports PROJ 6 |
| shapelib                | Unused                 | Removed               | N/A               | PROJ dependency removed in shapelib 1.5.0 |
| sosi2osm                | Unused                 | Stil used             | Not yet           | [Upstream issue about PROJ 6.0.0 support](https://github.com/Gnonthgol/sosi2osm/issues/9) |
| spatialite_gui          | Unused                 | Still used            | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://www.gaia-gis.it/fossil/spatialite_gui/info/8349866db6b8eeea)<br/>5.0.0-beta1 has support for proj.h |
| spatialite-tools        | Unused                 | Still used            | Adopted           | Uses PROJ via libspatialite |
| SUMO                    | Unused                 | Still used / Unused   | Not yet / Adopted | [Upstream issue about PROJ 6.0.0 support](https://github.com/eclipse/sumo/issues/5299)<br/>
| survex                  | Unused                 | Unused                | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://trac.survex.com/ticket/102)<br/>1.4.0 has support for proj.h |
| Therion                 | Unused                 | Still used            | Adopted           | 5.4.4 supports proj.h for PROJ >= 5 & proj_api.h for PROJ < 5<br/>[Upstream issue about PROJ 6.0.0 support](https://github.com/therion/therion/issues/130) |
| Thuban                  | Still used             | Still used            | Not yet           | Last upstream release on 2009-09-21 |
| VTK                     | Still used             | Still used            | Adopted           | [Upstream issue about PROJ 6.0.0 support](https://gitlab.kitware.com/vtk/vtk/issues/17554).<br/>It seems a different solution, supporting both 4,5 & 6, has been [merged now](https://gitlab.kitware.com/vtk/vtk/merge_requests/5582)<br/>[Upstream issue about PROJ 8.0.0 support](https://gitlab.kitware.com/vtk/vtk/-/issues/18130) |
| Xastir                  | Removed                | Removed               | N/A               | [Upstream issue about PROJ 6.0.0 support](https://github.com/Xastir/Xastir/issues/47) |
| XyGrib                  | Unused                 | Still used            | Not yet           | [Upstream issue about PROJ 6.0.0 support](https://github.com/opengribs/XyGrib/issues/200) |
