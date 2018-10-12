**WARNING**: the below information regarding the hpgn_ntv2.zip is of historical interest. With PROJ 6, the proj-datumgrid-north-america package will contain those grids, still in the NTv2 format, but with the original values of the .los/.las files, that is to say, without any negation of the offset values. That is those grids from the proj-datumgrid-north-america package, when used with `+proj=hgridshift +grids=XXhpgn.gsb`, will transform from NAD83 to NAD83(HARN)


***

With the support of [i-cubed](http://www.i-cubed.com), I (Frank Warmerdam) have written tools to translate the HPGN grids from NOAA/NGS from `.los/.las` format into NTv2 format for convenient use with PROJ.4.  This project included implementing a [.los/.las reader](https://github.com/OSGeo/gdal/tree/trunk/gdal/frmts/raw/loslasdataset.cpp) for GDAL, and an [NTv2 reader/writer](https://github.com/OSGeo/gdal/tree/trunk/gdal/frmts/raw/ntv2dataset.cpp).  Also, a script to do the bulk translation was implemented in https://github.com/OSGeo/gdal/tree/trunk/gdal/swig/python/samples/loslas2ntv2.py.  The command to do the translation was: 

```bash
  loslas2ntv2.py -auto *hpgn.los
```

As GDAL uses NAD83/WGS84 as a pivot datum, the sense of the HPGN datum shift offsets were negated to map from HPGN to NAD83 instead of the other way.  The files can be used with PROJ.4 like this:

```bash
  cs2cs +proj=latlong +datum=NAD83 
        +to +proj=latlong +nadgrids=./azhpgn.gsb +ellps=GRS80

# input:
-112 34

# output:
111d59'59.996"W 34d0'0.006"N -0.000
```

This was confirmed against the [NGS HPGN calculator](http://www.ngs.noaa.gov/cgi-bin/nadcon2.prl).

The grids are available at http://download.osgeo.org/proj/hpgn_ntv2.zip

Use at your own risk!

See Also: [HTDPGrids](HTDPGrids)