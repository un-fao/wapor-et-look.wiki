## Relative Root Zone Soil Moisture (RSM) data components (beta product)  

Soil moisture availability is one of the most important parameters governing biomass production and evapotranspiration. Lack of soil moisture (soil moisture stress) can seriously hamper biomass growth by reducing vegetation transpiration. Soil moisture is directly released to the atmosphere from the top soil through evaporation and from the vegetation cover through transpiration. 
Evaporation reduces as vegetation cover increases. Soils fully covered by vegetation experience very little evaporation as nearly all of the available energy is captured by the vegetation cover and used for transpiration. Transpiration drives the transport of soil moisture from the sub soil through plant roots. The root zone may hold more water and enables the plant to continue with transpiration even when the top soil is dry.  

### WaPOR data components.  

Relative soil moisture content and soil moisture stress is produced at both levels at a dekadal temporal resolution. Soil moisture stress is an intermediate data components that is used as input to other data components and are not published through WaPOR. Relative soil moisture content is published as a beta product. 
Soil moisture content varies strongly in time and place.  Within the WaPOR area of interest extremes occur in northern Africa and the Middle East where relative soil moisture content is very low throughout the year (with the exception of areas close to rivers) and the equatorial region which is characterised by high relative soil moisture content throughout the year. Other areas generally show more seasonal variation in soil moisture content. Pixel values of relative soil moisture content range between 0 and 1, where 0 is equal to the soil moisture content at wilting point and 1 is equal to the soil moisture content at field capacity. Soil moisture stress values also range between 0 and 1, where 0 means no stress and 1 maximum stress. 

***Table x: Overview of the (intermediate) data components related to Soil Moisture***  

|Data component	| Unit |Range |	Use | Temporal resolution |  
|--|--|--|--|--|
|Relative Soil Moisture Content | - | 0-1 | Used to calculate E and T | dekadal |
|Soil Moisture Stress | - | 0-1	| Used to calculate E and T and to adjust NPP for the effect of soil moisture stress | dekadal |

### Methodology  
The methodology applied for calculating relative soil moisture content and soil moisture stress is based on the correlation between Land Surface Temperature (LST, derived from thermal infrared imagery), vegetation cover (derived from the NDVI) and soil moisture content. This is also known as the triangle method (Carlson, 2007). External input data required are visual/NIR and thermal imagery. *(An alternative approach is based on the use of radar imagery from ASCAT. WaPOR data production partners apply the LST method as it has a higher resolution and therefore provides a better representation of the spatial variability of soil moisture content. It is also a better indicator for the water content in the root zone in the sub-soil than radar methods which are only able to observe soil moisture content in the top layer of the soil. The moisture content of these two soil layers is not necessarily correlated. The results based on radar also tend to be less accurate for areas with moderate to dense vegetation cover.)*  

The triangle method is named after the shape of the scatter plot that emerges when all pixels in an image are plotted with NDVI on one axis and temperature on the other axis. Discarding outliers, a triangle shape appears, delineated by two marked boundaries (see below figure). These boundaries represent two physical conditions of water availability at the land surface, called the cold edge and the warm edge. At the cold edge, water is readily available and the soil moisture content is at field capacity. Evapotranspiration takes place at maximum rate, with the latent heat flux at its maximum and the sensible heat flux at zero. In this situation, the LST is close to the ambient air temperature. At the warm edge no soil moisture is available and evapotranspiration and the latent heat flux are equal to zero.  

Incoming radiation increases LST. This increase depends on the vegetation cover (NDVI). The LST increase is highest when no vegetation is present and smallest when vegetation fully covers the land surface. Therefore, the difference between the cold and the warm edge is largest for bare soil and smallest for fully vegetated surfaces. In general, LST is lower when the soil moisture content and/or the vegetation cover are higher.

![Scatter-plot-of-NDVI-versus-surface-radiant-temperature-for-an-NS001-image-over-Walnut.png](https://bitbucket.org/repo/LbaLA5k/images/1322891810-Scatter-plot-of-NDVI-versus-surface-radiant-temperature-for-an-NS001-image-over-Walnut.png)  
***Figure *: An example of a scatter plot of NDVI versus surface radiant temperature taken from Carlson (2007). The cold edge on the left side and the warm edge on the right side of the point cloud are clearly distinguishable.***  

A drawback of this method is that it requires calibration by manual selection of references pixels for each thermal image. This introduces subjectivity through the selection process and makes it difficult to operationalize for a larger area. This problem was overcome by the method developed by Yang et al. (2015). The original triangle method was modified by introducing the effect of stomatal closure of vegetation under dry condition as a result of water stress (Moran et al., 1994). As a result, the temperature of the warm edge at a fully vegetated surface becomes higher than under wet conditions. This results in a trapezoid shape as depicted in below figure, taken from the improved trapezoid method  of Yang et al. (2015).  

The trapezoid, corners numbered A, B, C, D, are defined by the linear relationship between LST and vegetation cover under the two extreme conditions of the cold edge and the warm edge. The top line segment (A – B) shows this relationship under completely dry conditions (no available soil moisture). Point A represents bare soil. Point B represents full vegetation cover. The bottom line segment (D – C) represents soil moisture at field capacity. Again, on the left side (D) for bare soil and on the right side (C) for full vegetation cover. This linear relationship between LST and vegetation cover (under equal soil moisture conditions) is not only true for the extreme conditions but for each value of the soil moisture content, as shown by the soil wetness isolines in below figure.  

![trapezoid.png](https://bitbucket.org/repo/LbaLA5k/images/3338255622-trapezoid.png)  
***Figure x: The trapezoidal vegetation coverage (Fc) / land surface temperature (LST) space (transposed axis). Points A, B, C and D are estimated for each separate pixel using modified Penman/Monteith equations. Source: Yang et al., 2015.***  

The relative soil moisture content of a specific location (e.g. point E) can be derived from its relative distance to the cold edge (a) and warm edge (b) using:  
![SMC1.png](https://bitbucket.org/repo/LbaLA5k/images/2484809100-SMC1.png)  
Where:  
![SMC2.png](https://bitbucket.org/repo/LbaLA5k/images/2142607268-SMC2.png)  
![SMC3.png](https://bitbucket.org/repo/LbaLA5k/images/1383773562-SMC3.png)