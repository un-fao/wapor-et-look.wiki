*[Evapotranspiration (AETI)](../WaPOR_data_components_and_methodology/AETI), [Land Cover Classification (LCC)](../WaPOR_data_components_and_methodology/LCC), [Net Primary Productivity (NPP)](../WaPOR_data_components_and_methodology/NPP), [Precipitation (PCP)](../WaPOR_data_components_and_methodology/PCP), [Phenology (PHE)](../WaPOR_data_components_and_methodology/PHE), [Quality layers (QUAL)](../WaPOR_data_components_and_methodology/QUAL), [Reference Evapotranspiration (RET)](../WaPOR_data_components_and_methodology/RET), [Soil moisture (RSM)](../WaPOR_data_components_and_methodology/RSM), [Total Biomass Production (TBP)](../WaPOR_data_components_and_methodology/TBP) and [Water Productivity (WP)](../WaPOR_data_components_and_methodology/WP)*  

## Reference Evapotranspiration (RET) data component

Reference evapotranspiration (RET) is defined as the evapotranspiration from a hypothetical reference crop. It simulates the behaviour of a well-watered grass surface and can be used to estimate potential ET for different crops by applying predefined crop coefficients. This information can be used in the design of irrigation schemes. Together with estimates of the evaporation, transpiration and interception, crop coefficients may be derived as the ratio between ETIa and RET. This information may be combined with land cover maps, to infer crop coefficients during the growing season for different type of crops. RET is not influenced by land cover and can be calculated using standard weather measurements and solar radiation.

### WaPOR data component

The reference evapotranspiration data component (RET) is produced at a spatial resolution of 20 km. The data are produced on a daily basis and pixel values represent the daily Reference ET<sub>24</sub> in mm/day. The highest reference evapotranspiration values can be found in the Sahara desert and on the southern part of the Arabian Peninsula where RET values can reach 16 mm/day. Here, temperature and incoming solar radiation are high as it is close to the equator and the relative humidity is low. This creates potential for high evapotranspiration, though little water is actually available to fill this potential. The equatorial rain forests have a lower reference evapotranspiration compared to the desert area as the relative humidity is high, suppressing the potential for evapotranspiration. In this area, the RET ranges from 1 to 5 mm/day.

***Table X: Overview of RET data component***

|Data component|Unit|Range|Use|Temporal resolution|
|--|--|--|--|--|
|Reference ET|mm/day| 0.5-16 | Can be used to estimate potential ET for different crops by applying predefined crop coefficients | daily|

### Methodology
Reference evapotranspiration is calculated in a similar way as evaporation and transpiration, applying the Penman-Monteith equation. The main differences are that for calculating RET some of the variables are predefined (i.e. crop height, bulk surface resistance and albedo) and E and T are not calculated separately. The theoretical background behind the Penman-Monteith equation is given in the evapotranspiration methodology description.  

![RET1.png](https://bitbucket.org/repo/LbaLA5k/images/3451846447-RET1.png)  

where:  
&lambda;    = latent heat of evaporation [J kg<sup>-1</sup>]  
E	    = evaporation [kg m<sup>-2</sup> s<sup>-1</sup>]  
T	    = transpiration [kg m<sup>-2</sup> s<sup>-1</sup>]  
R<sub>n</sub>	     = net radiation [W m<sup>-2</sup>]   
G 	     = soil heat flux [W m<sup>-2</sup>]  
&rho:<sub>a</sub> 	     = air density [kg m<sup>-3</sup>]  
c<sub>p</sub> 	     = specific heat of dry air [J kg<sup>-1</sup> K<sup>-1</sup>]   
e<sub>a</sub> 	     = actual vapour pressure of the air [Pa]  
e<sub>s</sub> 	     = saturated vapour pressure [Pa]   
&Delta; 	     = slope of the saturation vapour pressure vs. temperature curve [Pa K<sup>-1</sup>]   
&gamma; 	     = psychrometric constant [Pa K<sup>-1</sup>]  
r<sub>a</sub> 	     = aerodynamic resistance [s m<sup>-1</sup>]   
The soil heat flux G is considered to be net 0 for the whole day.  

The aerodynamic equation for the reference crop is parametrized taking into account the crop height of 0.12m,   

![RET2.png](https://bitbucket.org/repo/LbaLA5k/images/2336882715-RET2.png)  
where  
&mu;<sub>obs</sub>    = the wind speed [m<sup>-1</sup>] at observation height of 10m  
r<sub>s</sub>    = bulk surface resistance [s m<sup>-1</sup>]  

The resistance to vapour flow from the transpiring reference crop is set to 70 sm<sup>-1</sup>. &Delta;, &gamma; and &rho;<sub>a</sub> are a function of air temperature and elevation.  

[The net radiation R<sub>n</sub>](../WaPOR_data_components_and_methodology/AETI#markdown-header-net-radiation),  is solved using the radiation balance:  
![RET3.png](https://bitbucket.org/repo/LbaLA5k/images/4107721620-RET3.png)  
where:  
&alpha;<sub>0</sub>    = the surface albedo [-] (a fixed albedo of 0.23 is used for the reference crop)  
R<sub>s</sub>     = incoming solar radiation [W m<sup>-2</sup>]  
L&ast;     = net long wave radiation [W m<sup>-2</sup>]  
I     = the energy needed for interception [W m<sup>-2</sup>], which is set at 0 for calculating RET.  
For more information on the parameterization, see FAO report 56, page 21 (Allen, 1998).  

### Processing approach  
The input data components for the production of reference evapotranspiration (RET) are daily meteorological and solar radiation data. The FAO-56 procedure for the calculation of reference evapotranspiration has been split into two steps; one for obtaining the meteorological data, the other for calculating the reference evapotranspiration. The evapotranspiration of a well-watered field of grass is calculated under the current atmospheric conditions with the albedo for grass set to 0.23.  

### Challenges
Since RET is produced at a resolution of 20 km, it has limited information on spatial variation compared to the other data components at level 2 (100m) and level 3 (30m).

### Functions and flowcharts
|**(Intermediate) data component**|**Functions**|**Module**|
|--|--|--|
|[1 Meteorological data](../Intermediate_Data_Components/Weather)|Saturated_vapour_pressure_daily<br>Air_pressure_daily <br>Vapour_pressure_from_specific_humidity<br>Vapour_pressure_from_dewpoint_daily<br>Air_temperature_kelvin_daily<br>Dry_air_density_daily <br>Moist_air_density_daily<br>Air_density_daily<br>Latent_heat_daily<br>Slope_saturated_vapour_pressure_daily<br>Vapour_pressure_deficit_daily<br>Psychrometric_constant_daily|[Meteo](../../src/master/ETLook/meteo.py)|  
|2 Reference evapotranspiration|longwave_radiation_fao_etref<br>net_radiation_grass|[Radiation](../../src/master/ETLook/radiation.py)|
|2 Reference evapotranspiration|et_reference<br>et_reference_mm|[evapotranspiration](../../src/master/ETLook/evapotranspiration.py)|

#### Meteorological data (NRT processing, using GEOS-5)  
![meteo_NRT.png](https://bitbucket.org/repo/LbaLA5k/images/31928006-meteo_NRT.png)  

#### Meteorological data (final processing, using AgERA5)  
![meteo_final.png](https://bitbucket.org/repo/LbaLA5k/images/3566949310-meteo_final.png)  

#### Reference evapotranspiration  
![et_reference.png](https://bitbucket.org/repo/LbaLA5k/images/952200201-et_reference.png)