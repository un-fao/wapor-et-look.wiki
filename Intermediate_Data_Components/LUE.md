*[Albedo](./Intermediate_Data_Components/ALB), [fAPAR](./Intermediate_Data_Components/fAPAR), [Land Surface Temperature](./Intermediate_Data_Components/LST), [Light Use Efficiency (LUE)](./Intermediate_Data_Components/LUE), [NDVI ](./Intermediate_Data_Components/NDVI), [Precipitation](./Intermediate_Data_Components/Precipitation), [Solar radiation](./Intermediate_Data_Components/SolarRadiation), [Statics](./Intermediate_Data_Components/Statics) and [Weather data](./Intermediate_Data_Components/Weather)*  

## Light use efficiency  

Light or radiation use efficiency is a land cover specific variable that denotes how well the vegetation can convert the energy from the absorbed sunlight into biomass, and is expressed in kg dry matter produced per GJ of PAR absorbed.  

There are at least three commonly used definitions of photosynthetic LUE based on (1) incident radiation, (2) total absorbed light, and (3) radiation absorbed by photosynthetically active vegetation (Gitelson et al, 2018).  In WaPOR we use the last definition with light use efficiency expressed in kilograms (kg) dry matter (DM) produced per Gigajoule (GJ) of photosynthetically active radiation (PAR) absorbed: kgDM/GJPA. In scientific literature light use efficiency is often expressed in gram carbon per Megajoule (gC/MJ). Schlesinger (1991) noted that the [carbon content of biomass is almost always found to be between 45 and 50% of dry matter biomass](http://www.fao.org/forestry/17111/en/). In the current WaPOR analyses a carbon fraction of 0.45 in organic matter is assumed, which means the conversion is gDM = 0.45 gC, and together with 1kg/GJ = 1 g/MJ, we can convert:  

![LUE1a.png](https://bitbucket.org/repo/LbaLA5k/images/561112908-LUE1a.png)  

![LUE1.png](https://bitbucket.org/repo/LbaLA5k/images/618076126-LUE1.png)

One can distinct real and maximum light use efficiency, where LUE<sub>real</sub> = LUE<sub>max</sub> * stress (mainly soil moisture and temperature related stress). Since stress is already added to the NPP calculation of WaPOR the LUE used in WaPOR is the LUE<sub>max</sub>. The approach does not take into consideration that maximum light use efficiency may not be constant over the cropping season as the physiological conditions of the plant varies with time (e.g. chlorophyl content).  

Absorbed PAR (aPAR) is the amount of PAR actually absorbed by canopy layers, taking into account PAR reflected off the canopy back into the atmosphere and PAR reflected off the soil or background material back into the canopy. It is not the same as intercepted PAR (iPAR) which is the amount of PAR caught by various canopy layers as the PAR incident at the canopy top travels down through canopy layers to the ground. The difference between iPAR and aPAR depends on canopy closure, coverage over the background materials, canopy composition, density, and reflectance. If canopy has complete, dense coverage and consists of green leaves, iPAR could be a good proxy of aPAR. For open canopies, iPAR and aPAR may differ.  

### WaPOR application  

Light use efficiency is used as an input to convert the (potential) maximum [NPP](../WaPOR_data_components_and_methodology/NPP) value to actual NPP.   

### Methodology  

The light use efficiency factors applied in WaPOR NPP calculations are based on the natural vegetation and cropland as classified in the L2 [land cover (LCC)](../WaPOR_data_components_and_methodology/LCC) maps. Because the land cover and crop maps for Level 3 are produced at a later stage, the calculation of NPP at L3 also uses light use efficiency factors based on the L2 WaPOR land cover classes.  

The LUE values for non-crop land have been derived from the Copernicus Global Land Component – Dry Matter Productivity algorithm [theoretical basis document](https://land.copernicus.eu/global/sites/cgls.vito.be/files/products/GIOGL1_ATBD_DMP_I2.00.pdf) . The table below gives an overview of the optimized LUE values per IGBP land cover class.  

***Table x: WaPOR land cover classes with parameterized Light Use Efficiency (LUE) values for all three levels (derived from the WaPOR NPP data manual v2 document)***

|WaPOR land cover L2					|WaPOR land cover L3	|LUEmax [kgDM/GJPA]|
|--|--|--|
|Tree							|Tree cover (closed)	|2.23|
|							|Tree cover (open)	|2.23|
|Tree cover: closed needleleaved, evergreen (>40%)	|			|1.98|
|Tree cover: closed broadleaved, evergreen (>40%)	|			|2.56|
|Tree cover: closed needleleaved, deciduous (>40%)	|			|1.85|
|Tree cover: closed broadleaved, deciduous (>40%)	|			|1.99|
|Tree cover: closed, mixed leaf type (broadleaved and needleleaved)|		|2.23|
|Tree cover: closed unknown forest type			|			|2.23|
|Tree cover: open needleleaved, evergreen (15-40%)	|			|1.98|
|Tree cover: open broadleaved, evergreen (15-40%)	|			|2.56|
|Tree cover: open needleleaved, deciduous 15-40%)	|			|1.57|
|Tree cover: open broadleaved, deciduous 15-40%)	|			|2.48|
|Tree cover: open, mixed leaf type (broadleaved and needleleaved)	|	|2.23|
|Tree cover: open unknown forest type			|			|2.23|
|Shrub							|Shrubland		|2.10|
|Grassland						|Grassland		|2.39|
|Urban							|Urban			|1.42|
|Bare soil/sparse vegetation				|Bare soil		|1.42|			
|Waterbodies						|Water			|0   |
|Wetlands						|Wetlands		|1.43|
|Cropland						|Cropland 		|2.70|
|Fallow							|Fallow			|2.70|

Crop specific Light Use Efficiency values can be found in scientific literature. However, these values should be carefully applied, as LUE values do not have a common basis due to the use of different definitions, and can greatly vary (Gitelson and Gamon, 2015). Kooman and Rabbinge (1996) found that the difference in light use efficiency of potatoes between years was larger than between cultivars within a given year, and partly attributed that to the differences in rainfall. According to Monteith (1972) the light use efficiency varies, in the absence of water shortage, only between c3 and c4 crops. This implies that the exact crop type does not need to be known (Bastiaanssen and Ali, 2003).  

When the LUE cannot be determined for unknown crops, perennial crops and fallow, a default LUE value 2.7 g/(MJ PAR) is used.  

Once the L3 crop maps are available, the NPP can be updated using correction factors containing maximum LUE values specific for each type of natural vegetation (e.g. woodland, shrubland and grassland) and crop type (C3 and C4). The LUE correction factor is the ratio between the actual LUE and the LUE applied for the NPP calculation in WaPOR. The user can multiply the (preliminary) NPP or TBP data with the LUE correction factor.  
 
The procedure to be followed is:  
![LUE2.png](https://bitbucket.org/repo/LbaLA5k/images/2664972023-LUE2.png)  

where:  
NPP<sub>crop</sub> = crop specific Net Primary Production (gC/m<sup>2</sup>)  
NPP<sub>WaPOR</sub> = Net Primary Production in WaPOR (gC/<m<sup>2</sup>)  
LUE<sub>max</sub>, WaPOR L2  = maximum Light Use Efficiency based on WaPOR L2 land cover (kgDM/GJPA)  
LUE<sub>max</sub>, crop = maximum Light Use Efficiency of the crop (kgDM/GJPA)  
LUE<sub>cf</sub> = Light Use Efficiency correction factor (-)  

The NPP for pixels classified as cropland or fallow in the L2 land cover classification has been calculated assuming a standard C3 crop with a Light Use Efficiency factor of 2.7 kgDM/GJPA. For cropland pixels the light use efficiency correction factor can be calculated as follows:  

![LUE3.png](https://bitbucket.org/repo/LbaLA5k/images/4084070251-LUE3.png)