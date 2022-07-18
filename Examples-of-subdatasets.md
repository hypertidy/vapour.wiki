Since vapour > 0.8.5 we can get sensible subdataset names from a source like

```R
x <- "WCS:https://elevation.nationalmap.gov/arcgis/services/3DEPElevation/ImageServer/WCSServer?r                                                                  equest=GetCapabilities"

vapour::vapour_sds_names(x)

 [1] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation"                               
 [2] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Hillshade%20Gray"              
 [3] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Aspect%20Degrees"              
 [4] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Aspect%20Map"                  
 [5] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Contour%2025"                  
 [6] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Hillshade%20Elevation%20Tinted"
 [7] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Height%20Ellipsoidal"          
 [8] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_GreyHillshade_elevationFill"   
 [9] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Hillshade%20Multidirectional"  
[10] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Slope%20Map"                   
[11] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Slope%20Degrees"               
[12] "WCS:https://elevation.nationalmap.gov:443/arcgis/services/3DEPElevation/ImageServer/WCSServer?version=2.0.1&coverage=DEP3Elevation_Contour%20Smoothed%2025" 
```

Please note that these aren't guaranteed to work, for example 7 above failed at time of writing, but the other examples were ok. 



![image](https://user-images.githubusercontent.com/4107631/179445513-44c1f0c2-21c8-43fd-83c0-f44c5a669221.png)


![image](https://user-images.githubusercontent.com/4107631/179445538-91d80e8c-207b-4330-b469-373987eef6a9.png)


