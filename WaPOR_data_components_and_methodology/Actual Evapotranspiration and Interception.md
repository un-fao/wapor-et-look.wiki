Evapotranspiration is the sum of the soil evaporation (E), canopy transpiration (T) and interception (I). The interception describes the rainfall intercepted by the leaves of the plants that will be directly evaporated from their surface. The Evaporation, Transpiration and Interception are limited by [climate](Meteorological%20Data) (wind speed, [radiation](Solar%20Radiation) and air temperature) and soil conditions ([soil moisture content](Relative%20Root%20Zone%20Soil%20Moisture)).  The sum of all three parameters i.e. the Actual Evapotranspiration and Interception (ETIa) can be used to quantify the agricultural water consumption. In combination with biomass production or yield it is possible to derive the agricultural water productivity.  

## WaPOR data components  
The [evapotranspiration](../WaPOR_data_components_and_methodology/AETI)   data components (E, T, I) are produced using the same processing chain at all resolution levels. The data are delivered at a dekadal basis at all levels where pixel values represent the average daily E, T, I and ETIa values  for that specific dekad in mm/day. The WaPOR database also provides monthly and annual sums.  

***Table x: Overview of E, T, I and ETIa data components***  

|Data component|Unit|Range|Use|Temporal resolution|
|--|--|--|--|--|
|Evaporation|mm/day<br>mm/year|0-2<br>-|Measures soil evaporation in a dekad<br>Accumulated soil evaporation over a year|dekadal<br>annual|
|Transpiration|mm/day<br>mm/year|0-10<br>-|Measures canopy transpiration in a dekad<br>Accumulated canopy transpiration over a year|dekadal<br>annual|
|Interception|mm/day<br>mm/year|0-2<br>-|Measures canopy interception in a dekad<br>Accumulated canopy interception over a year|dekadal<br>annual|
|Actual evapotranspiration and interception (ETIa)|mm/day<br>mm/year|0-12<br>-|Can be used to quantify the agricultural water consumption. In combination with biomass production or yield, it is possible to derive the agricultural water productivity.<br>Accumulated ETIa over a year|dekadal<br>annual|  

Average daily E, T, I and ETIa values can be converted into volume for a specific area, e.g. 1 mm = 1 l/m<sup>2</sup> or 1 mm = 10 m<sup>3</sup>/ha. The range of values for evaporation is for land, on open water, one would find values up to 15 mm/day. 

### Methodology  
The method to calculate E and T is based on the ETLook model described in Bastiaanssen et al. (2012).  It uses the Penman-Monteith (P-M) equation, adapted to remote sensing input data.  

The Penman-Monteith equation (Monteith, 1965) predicts the rate of total evaporation and transpiration using commonly measured [meteorological data](Meteorological%20Data) ([solar radiation](Solar%20Radiation), air temperature, vapour pressure and wind speed). It has become the FAO standard for calculating the actual and reference evapotranspiration. FAO irrigation and drainage paper 56 ([Allen et al., 1998](https://www.fao.org/3/X0490E/x0490e00.htm)) describes the method in detail . The reader is advised to consult this document for detailed information on the use of the P-M equation and guidelines regarding the calculation of evapotranspiration.  

The Penman-Monteith equation is also known as the combination-equation because it combines two fundamental approaches to estimate evaporation (Allen et al., 2005). These are the surface energy balance equation and the aerodynamic equation. The Penman-Monteith equation is expressed as:  

![AET1.png](https://bitbucket.org/repo/LbaLA5k/images/3088941003-AET1.png)  

$$ \lambda ET = \frac{\Delta \cdot (R_{n} - G) + \rho_{a} \cdot c_{p} \cdot \frac{e_{s} - e_{a}}{r_{a}}}{\Delta + \gamma \cdot (1 + \frac{r_{s}}{r_{a}})} $$


where:  
&lambda;    = latent heat of evaporation [J kg<sup>-1</sup>]  
E    = evaporation [kg m<sup>-2</sup> s<sup>-1</sup>]  
T    = transpiration [kg m<sup>-2</sup> s<sup>-1</sup>]  
R<sub>n</sub>    = net radiation [W m<sup>-2</sup>]   
G    = soil heat flux [W m<sup>-2</sup>]  
&rho;<sub>a</sub>    = air density [kg m<sup>-3</sup>]  
c<sub>p</sub>    = specific heat of dry air [J kg<sup>-1</sup> K<sup>-1</sup>]   
e<sub>a</sub>    = actual vapour pressure of the air [Pa]  
e<sub>s</sub>    = saturated vapour pressure [Pa] which is a function of the air temperature    
&Delta;     = slope of the saturation vapour pressure vs. temperature curve [Pa K<sup>-1</sup>]   
&gamma;    = psychrometric constant [Pa K<sup>-1</sup>]  
r<sub>a</sub>    = aerodynamic resistance [s m<sup>-1</sup>]    
r<sub>s</sub>    = bulk surface resistance [s m<sup>-1</sup>]  

The ETLook model solves two versions of the P-M equation: one for the soil evaporation (E) and one for the canopy transpiration (T):  

![AET2.png](https://bitbucket.org/repo/LbaLA5k/images/1086718260-AET2.png)  

$$ \lambda E = \frac{\Delta \cdot (R_{n, soil} - G) + \rho_{a} \cdot c_{p} \cdot \frac{e_{s} - e_{a}}{r_{a, soil}}}{\Delta + \gamma \cdot (1 + \frac{r_{s, soil}}{r_{a, soil}})} $$

and  

![AET3.png](https://bitbucket.org/repo/LbaLA5k/images/2965100079-AET3.png)  

$$ \lambda T = \frac{\Delta \cdot (R_{n, canopy} - G) + \rho_{a} \cdot c_{p} \cdot \frac{e_{s} - e_{a}}{r_{a, canopy}}}{\Delta + \gamma \cdot (1 + \frac{r_{s, canopy}}{r_{a, canopy}})} $$

The two equations differ with respect to the net available radiation (R<sub>n,soil</sub> and R<sub>n,canopy</sub>) as well as the aerodynamic and surface resistance (r<sub>a,soil</sub>, r<sub>s,soil</sub> and  r<sub>a,canopy</sub>,r<sub>s, canopy</sub>). Furthermore, the soil heat flux (G) is not taken into account for transpiration.  

The Net Radiation and the Aerodynamic and Surface Resistance are discussed in more detail below. The other parameters of the equation are not taken into further consideration, as these are constants or variables that can be derived directly from mathematical relationships.  

The main concepts of the ETLook model are illustrated in the schematic representation below.  

![ETlookScheme_new.png](https://bitbucket.org/repo/Lbe5nML/images/3626906129-ETlookScheme_new.png)  

***Figure x: Schematic diagram illustrating the main concepts of the ETLook model, where two parallel Penman-Monteith equations are solved. For transpiration the coupling with the soil is made via the subsoil or root zone soil moisture content whereas for evaporation the coupling is made via the soil moisture content of the topsoil. Interception is the process where rainfall is intercepted by the leaves and evaporates directly from the leaves using energy that is not available for transpiration.***  

#### Net radiation   
The [net radiation R<sub>n</sub>](Solar%20Radiation) represents the available energy at the earth’s surface, which can be described by the radiation balance:  

![AET4.png](https://bitbucket.org/repo/LbaLA5k/images/2537088976-AET4.png)

$$ R_{n} = (1 - \alpha_{0}) \cdot R_{S} - L^{*} - I $$

where &alpha;<sub>0</sub> is the surface albedo [-], R<sub>s</sub> is incoming [solar radiation](Solar%20Radiation) [W m<sup>-2</sup>], L* is net long wave radiation [W m<sup>-2</sup>], I represents energy dissipation due to interception losses [W m<sup>-2</sup>].   

The net radiation is derived differently for the soil and canopy. Leaf area index I<sub>lai</sub>, a measure of canopy density, is used to separate the net radiation into soil net radiation and canopy net radiation. An increase in leaf area index results in an exponential decrease in the fraction of the radiation available for the soil as more is captured by the canopy. The division is calculated using Beer’s law (which describes the attenuation of light through a material), leading to the following descriptions of soil and canopy net radiation:  

![AET5.png](https://bitbucket.org/repo/LbaLA5k/images/3043168425-AET5.png) 

$$ R_{n, soil} = R_{n} \cdot {\rm e}^{-a \cdot I_{LAI}} $$

![AET6.png](https://bitbucket.org/repo/LbaLA5k/images/1869230022-AET6.png)  

$$ R_{n, canopy} = R_{n} \cdot (1 - {\rm e}^{-a \cdot I_{LAI}}) $$

where a is the light extinction factor for net radiation [-].  

The leaf area index (LAI) I<sub>lai</sub> [m<sup>2</sup>m<sup>-2</sup>] describes the amount of green leaf area per unit of soil area. A leaf area index equal to zero indicates that there is no vegetation present, a leaf area index larger than zero indicates the presence of green leaves. The [NDVI](Normalized%20Difference%20Vegetation%20Index) I<sub>ndvi</sub> [-] is used to derive\ I<sub>lai</sub>.  This is done in two steps. First, NDVI is used to calculate vegetation cover c<sub>veg</sub>, which is subsequently converted into leaf area index. The two equations below describe this conversion for a specific range of the NDVI value.  

![AET7c.png](https://bitbucket.org/repo/LbaLA5k/images/4265354450-AET7c.png)

$$
c_{veg} = 
\left\{ 
  \begin{array}{ c l }
    0 & \quad I_{NDVI} \le 0.125 \\
    1 - (\frac{nd_{max} - I_{NDVI}}{nd_{max} - 0.125})^{0.7} & \quad 0.125 < I_{NDVI} < nd_{max} \\ 
    1 & \quad I_{NDVI} \ge nd_{max} \\ 
  \end{array}
\right.
$$

The constant $nd_{max}$ is set at 0.91 for L1 300m data, and at 0.85 for L2 100m and L3 20m data. 

The second step is the conversion from vegetation cover to leaf area index I<sub>lai</sub> according to the following relationships:   

![AET7b.png](https://bitbucket.org/repo/LbaLA5k/images/3488486496-AET7b.png)

$$
I_{LAI} = 
\left\{ 
  \begin{array}{ c l }
    0 & \quad I_{NDVI} \le 0.125 \\
    \frac{ln(-(c_{veg} - 1))}{-0.45} & \quad 0.125 < I_{NDVI} \le 0.795 \\ 
    7.63 & \quad I_{NDVI} > 0.795 \\ 
  \end{array}
\right.
$$

This relationship has been derived using a large number of LAI functions compiled from literature (e.g. Carlson and Ripley, 1997; Duchemin, et al., 2006). The above relationship represents the average from these compiled relationships.  

Interception is the process where rainfall is intercepted by the leaves. This evaporates directly from the leaves and requires energy that is not available for transpiration. Interception I  [mm day<sup>-1</sup>] is a function of the vegetation cover, LAI and precipitation (P), expressed as (Hoyningen-Hüne, 1983, Braden, 1985):  

![AET8.png](https://bitbucket.org/repo/LbaLA5k/images/3944270747-AET8.png)  

$$ I_{mm} = 0.2 \cdot I_{LAI} \cdot (1 - \frac{1}{1 + \frac{c_{veg} \cdot P}{0.2 \cdot I_{LAI}}}) $$

Interception is relatively high with a small amount of precipitation, with the fraction intercepted decreasing quickly as precipitation increases. The maximum interception is determined by the LAI. The energy I needed to evaporate I_{mm} is calculated as follows:  

![AET9.png](https://bitbucket.org/repo/LbaLA5k/images/2738986216-AET9.png)  

$$ I = I_{mm} \cdot \frac{\lambda}{86400} $$

where:  
&lambda;	latent heat of evaporation [J kg<sup>-1</sup>]  

The net long wave radiation L*, i.e. the difference between the incoming and outgoing long wave radiation, is computed using the formulation described in FAO report no 56 (Allen et al., 1998). This is a function of the air temperature (T<sub>a</sub>), actual vapour pressure (e<sub>a</sub>) and transmissivity (&tau;).  

As indicated above, the total evapotranspiration is obtained by summing the soil evaporation and canopy transpiration calculated from the Penman-Monteith equation and the interception by the leaves.  

#### Soil heat flux (G)  

The soil heat flux G is required to calculate evaporation from the soil surface. It is calculated according to FAO report no 56 (Allen et al., 1998). For northern latitudes, the maximum value for G is recorded in May. For southern latitudes this occurs in November. For northern latitudes it is calculated with the equation below. -&pi;/4 is replaced by 3&pi;/4 for southern latitudes.  

![AET10.png](https://bitbucket.org/repo/LbaLA5k/images/1959131331-AET10.png)  

$$ G = \frac{\sqrt{2} \cdot A_{t, year} \cdot k \cdot sin(\frac{2 \cdot \pi \cdot J}{p} - \frac{\pi}{4})}{z_{d}} \cdot {\rm e}^{-a \cdot I_{LAI}} $$

where:  
A<sub>t,year</sub>     = yearly air temperature amplitude [K]  
k 		    = soil thermal conductivity [W m<sup>-1</sup> K<sup>-1</sup>]  
J		    = day of year [-]  
p		    = number of days in year [-]  
z<sub>d</sub> 		    = damping depth [m]  
I<sub>lai</sub>		    = leaf area index [-]  
&alpha;		    = light extinction factor for net radiation [-]   

The damping depth (z<sub>d</sub>) and the soil thermal conductivity (k) depend on soil characteristics. Usually these are taken as constants. The yearly air temperature amplitude is derived from climatic data.  

#### Surface resistances (r<sub>s</sub>)    
The surface resistances in the Penman-Monteith equations describe the influence (resistance) of the soil and the canopy on the flow of vapour in relation to evaporation and transpiration.  

The soil resistance r<sub>s,soil</sub> is modelled using the minimal soil resistance r<sub>soil,min</sub> and relative soil moisture content S<sub>e</sub> by means of a constant power function (Camillo and Gurney, 1986; Clapp and Hornberger, 1978; Dolman, 1993; Wallace et al., 1986):  

![AET11a2.png](https://bitbucket.org/repo/LbaLA5k/images/2921439741-AET11a2.png)

$$ r_{s, soil} = r_{soil, min} \cdot S_{e}^{-1.5} $$

The canopy resistance is a function of the leaf area index, minimum stomatal resistance r<sub>canopy,min</sub> and a number of reduction factors (Jarvis, 1976; Stewart, 1988).  The Jarvis-Stewart parameterization describes the joint response of soil moisture and LAI on transpiration considering meteorological conditions (solar radiation, temperature and relative humidity &phi;):  

![AET11.png](https://bitbucket.org/repo/LbaLA5k/images/2852979083-AET11.png)  

$$ r_{s, canopy} = \frac{r_{canopy, min}}{I_{LAI, eff}} \cdot \frac{1}{S{t} \cdot S{v} \cdot S{r} \cdot S{m}} $$

where:  
r<sub>canopy,min</sub>	    = minimum stomatal resistance [s m-1]  
I<sub>lai,eff</sub>		    = effective leaf area index [-] 
S<sub>t</sub> 	    = temperature stress [-], a function of minimum, maximum and optimum temperatures as defined by Jarvis (1976)  
S<sub>v</sub> 		    = vapour pressure stress induced due to persistent vapour pressure deficit [-]  
S<sub>r</sub> 		    = radiation stress induced by the lack of incoming shortwave radiation [-]  
S<sub>m</sub>		    = soil moisture stress originating from a lack of soil moisture in the root zone [-]  

The minimum stomatal resistance r<sub>canopy,min</sub> can have different values for different types of vegetation. This is derived from land cover information. The canopy resistance equation is based on a single leaf layer, therefore effective leaf area index has to be calculated as follows (Mehrez et al.,  1992; Allen et al., 2006a):  

![AET12.png](https://bitbucket.org/repo/LbaLA5k/images/2007807276-AET12.png) 

$$ I_{LAI, eff} = \frac{I_{LAI}}{0.3 \cdot I_{LAI} + 1.2} $$

#### Aerodynamic resistance (r<sub>a</sub>)  
The aerodynamic resistance determines the transfer of heat and water vapour from the evaporating surface into the air above the canopy. The aerodynamic resistance has to be calculated for both neutral and non-neutral conditions. Neutral conditions exist when turbulence is created by shear stress (wind) only. Buoyancy (thermal rise of air) causes unstable non-neutral conditions. Under neutral conditions the aerodynamic resistance for soil (r<sub>a,soil</sub>) and canopy (r<sub>a,canopy</sub>) can be computed (Allen et al., 1998; Choudhury et al., 1986; Holtslag, 1984) with:  

![AET13.png](https://bitbucket.org/repo/LbaLA5k/images/687506603-AET13.png) 

$$ r_{a, soil} = \frac{ln(\frac{z_{obs}}{z_{0, soil}}) \cdot ln(\frac{z_{obs}}{0.1 \cdot z_{0,soil}})}{k^{2} \cdot u_{obs}} $$

![AET14.png](https://bitbucket.org/repo/LbaLA5k/images/6016830-AET14.png)  

$$ r_{a, soil} = \frac{ln(\frac{z_{obs}-d}{z_{0, canopy}}) \cdot ln(\frac{z_{obs}-d}{0.1 \cdot z_{0,canopy}})}{k^{2} \cdot u_{obs}} $$

Where: 
k 		    = von Karman constant [-]  
u<sub>obs</sub> 		    = wind speed at observation height [m s<sup>-1</sup>]  
d		    = displacement height [m]  
z<sub>0,soil</sub>		    = soil surface roughness [m]   
z<sub>0,canopy</sub>	    = canopy surface roughness [m]  
z<sub>obs</sub> 		    = observation height [m]   

The soil and canopy surface roughness are derived from land cover and NDVI. Land cover classes are used to assign the obstacle height from which surface roughness to momentum (z<sub>0,m</sub>) is derived. To account for seasonal variation during the growing season, NDVI is used to scale the obstacle height for vegetation.  

Under non-neutral conditions also the turbulence generated by buoyancy should be included. The Monin-Obukhov similarity theory (Monin and Obukhov, 1954) is used to describe the effect of buoyancy on the turbulence by means of stability corrections:  

![AET15.png](https://bitbucket.org/repo/LbaLA5k/images/4113376989-AET15.png)  

$$ r_{a,soil} = \frac{ln(\frac{z_{obs}-d}{0.1 \cdot z_{0,soil}}) - \psi_{h,obs}}{k \cdot u_{*}} $$

![AET16.png](https://bitbucket.org/repo/LbaLA5k/images/2831424852-AET16.png)  

$$ r_{a,canopy} = \frac{ln(\frac{z_{obs}-d}{0.1 \cdot z_{0,m}}) - \psi_{h,obs}}{k \cdot u_{*}} $$


Where &psi;<sub>h,obs</sub> is the stability correction for heat which is a function of z<sub>obs</sub>, d and L, the Monin-Obukhov length defined as:  

![AET17.png](https://bitbucket.org/repo/LbaLA5k/images/3255021724-AET17.png)  

$$ L = \frac{\rho \cdot c_{p} \cdot u_{*}^{3} \cdot T_{a}}{k \cdot g \cdot H} $$

Where:  
T<sub>a</sub> = air temperature [K]  
u<&star;>*</sub> = friction velocity [m s<sup>-1</sup>]  
H  = sensible heat flux (see text below)  

The Monin-Obukhov length can be thought of as the height in the boundary layer at which the contribution of shear stress to turbulence is equal to the contribution of buoyancy to turbulence.   

Both the aerodynamic resistance under non-neutral conditions and the sensible heat flux, the source of this non-neutral condition, are unknown variables. They can only be solved through an iterative process. A first estimate of the sensible heat flux H using the definitions for r<sub>a,soil</sub> and r<sub>a,canopy</sub> under neutral conditions provides a first estimate for the Monin-Obukhov length. The stability corrections &psi;<sub>h,obs</sub> are then introduced in an iterative approach. When the iterations are converging, final values of evaporation and transpiration can be calculated. Iterations typically converge after only a small number of iterations (usually approximately 3).  

#### ET conversion to mm  
When the aerodynamic resistances are solved, evaporation and transpiration can be calculated. At this stage of the calculations they are still expressed as the available energy for evaporation and transpiration [W m<sup>-2</sup>], hence the notation: &lambda;ET, &lambda;E, &lambda;T in the P-M equation. These are then converted to mm:  

![AET18.png](https://bitbucket.org/repo/LbaLA5k/images/3168967511-AET18.png)  

$$ E = \lambda E \cdot \frac{t_{day}}{\lambda} = \lambda E \cdot \frac{864000}{2453780} \approx 0.035 \cdot \lambda E $$


Where t<sub>day</sub> is the number of seconds in a day (86,400) and &lambda; is the latent heat of evaporation which is a function of temperature, &lambda; at 293 K is equal to 2,453,780.  

A similar equation can be used for &lambda;ET, &lambda;T. The equation for &lambda; is as follows:  

![AET19.png](https://bitbucket.org/repo/LbaLA5k/images/1683735405-AET19.png)  

$$ \lambda = \lambda_{0} + c \cdot T $$

Where c = -2,361 J/kg/C and &lambda;<sub>0</sub> = 2,501,000 J/kg  

### Processing approach  
For implementation of the P-M equation in an operational environment using remote sensing data, the P-M equation is dissected to the level of the input data, consisting of 7 (final or intermediate) data components:  

![ETI_v2_Box8.png](https://bitbucket.org/repo/LbaLA5k/images/3444793977-ETI_v2_Box8.png)   

* Solar radiation, Weather data and Precipitation are daily inputs.  
* Soil moisture stress, NDVI and Surface albedo are dekadal inputs.  
* Calculating E and T requires input from all seven data components while I only requires input from NDVI and Precipitation.  
* Land Cover input is used to derive surface roughness and minimum stomatal resistance.  

### Challenges  
Some of the external input data sources (land surface temperature, meteorological data) have a lower spatial resolution than the level 2 and level 3 data components. The spatial variability of these data sources is therefore limited, thereby affecting the resulting E and T data component.   

The collection of optical satellite data can be hampered by the presence of clouds, reducing the information on temporal variability. Although both aspects are accommodated for within the data processing chain, its implications should be understood when considering the results: the quality of the E, T, and I data component is a combination of the accuracy of the algorithms and the quality of the external data. The NDVI quality layer is provided to indicate the quality of the external optical satellite  data. The LST quality layer is provided to indicate the quality of the external thermal satellite data which is used to compute the soil moisture stress.   

### Functions and flowcharts  
*Transpiration functions*  

|(Intermediate) data component| Functions|Module|
|--|--|--|
|1 Leaf Area Index   | vegetation_cover<br>leaf_area_index                |[Leaf](../../src/master/ETLook/leaf.py)|
|2 Surface Roughness |roughness_length<br>obstacle_height<br>development_height |[Roughness](../../src/master/ETLook/roughness.py)|
|3 Stress Factors    |stress_moisture<br>stress_radiation<br>stress_temperature<br>stress_vpd |[Stress](../../src/master/ETLook/stress.py)|
|[4 Net Radiation](Solar%20Radiation) |latent_heat_daily<br>air_pressure_daily <br>air_temperature_kelvin_daily<br>vapour_pressure_from_specific_humidity_daily <br>vapour_pressure_from_dewpoint_daily |[Meteo](../../src/master/ETLook/meteo.py)|
|[4 Net Radiation](Solar%20Radiation)     |interception_wm2<br>longwave_radiation_fao<br>net_radiation|[Radiation](../../src/master/ETLook/radiation.py)| 
|5 transpiration     |effective_leaf_area_index|[Leaf](../../src/masterETLook/leaf.py)|
|5 transpiration     |soil_fraction<br>net_radiation_canopy|[Radiation](../../src/master/ETLook/radiation.py)|
|5 transpiration     |initial_canopy_aerodynamic_resistance<br>initial_daily_transpiration|[Neutral](../../src/master/ETLook/neutral.py)|
|5 transpiration     |atmospheric_canopy_resistance<br>canopy_resistance|[Resistance](../../src/master/ETLook/resistance.py)|
|5 transpiration     |initial_friction_velocity_daily <br>initial_sensible_heat_flux_canopy_daily <br>transpiration<br>transpiration_mm |[Unstable](../../src/master/ETLook/unstable.py)|
|5 transpiration     |wind_speed_blending_height_daily|[Meteo](../../src/master/ETLook/meteo.py)|


*Evaporation functions*   

|(Intermediate) data component| Functions|Module|
|--|--|--|
|6 Soil Heat Flux |bare_soil_heat_flux<br>damping_depth <br>soil_thermal_conductivity <br>volumetric_heat_capacity <br>soil_fraction< br>net_radiation_soil <br>soil_heat_flux|[Radiation](../../src/master/ETLook/radiation.py)|
|6 Soil Heat Flux|latitude_rad|[Solar Radiation](../../src/master/ETLook/solar_radiation.py)|
|7 evapotranspiration|soil_fraction<br>net_radiation_soil|[Radiation](../../src/master/ETLook/radiation.py)|
|7 evapotranspiration|soil_resistance|[Resistance](../../src/master/ETLook/resistance.py)|
|7 evapotranspiration|initial_soil_aerodynamic_resistance<br>initial_daily_evaporation|[Neutral](../../src/master/ETLook/neutral.py)|
|7 evapotranspiration |evaporation<br>evaporation_mm <br>initial_friction_velocity_soil_daily <br>initial_sensible_heat_flux_soil_daily |[Unstable](../../src/master/ETLook/unstable.py)|
|7 evapotranspiration|wind_speed_blending_height_daily|[Meteo](../../src/master/ETLook/meteo.py)|
|7 evapotranspiration|daily_solar_radiation_toa|[Solar_radiation](../../src/master/ETLook/solar_radiation.py)|

#### Leaf Area Index  
![lai.png](https://bitbucket.org/repo/LbaLA5k/images/1250414397-lai.png)  

#### Surface Roughness  
![roughness.png](https://bitbucket.org/repo/LbaLA5k/images/3670679266-roughness.png)  

#### Stress Factors  
![stress.png](https://bitbucket.org/repo/LbaLA5k/images/2867138162-stress.png)  

#### Net Radiation NRT (using GEOS-5)     
![net_radiation_NRT.png](https://bitbucket.org/repo/LbaLA5k/images/2301774609-net_radiation_NRT.png)   

#### Net Radiation final (using ERA5)     
![net_radiation_final.png](https://bitbucket.org/repo/LbaLA5k/images/1060544564-net_radiation_final.png)   

#### Transpiration
![transpiration.png](https://bitbucket.org/repo/LbaLA5k/images/140091430-transpiration.png)  

#### Soil Heat Flux  
![soil_heat_flux.png](https://bitbucket.org/repo/LbaLA5k/images/4156833485-soil_heat_flux.png)  

#### Evaporation  
![evaporation.png](https://bitbucket.org/repo/LbaLA5k/images/3704767833-evaporation.png)