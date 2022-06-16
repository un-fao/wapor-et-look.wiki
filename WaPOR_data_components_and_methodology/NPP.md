*in progress*
## Net Primary Production (NPP) data component

Net Primary Production (NPP) is a fundamental characteristic of an ecosystem, expressing the conversion of carbon dioxide into biomass driven by photosynthesis. NPP is part of a family of definitions describing the carbon fluxes between the ecosystem and the atmosphere. Gross Primary Production (GPP) represents the carbon uptake by the standing biomass due to photosynthesis. NPP is the GPP minus autotrophic respiration, the losses caused by the conversion of basic products (glucose) to higher-level photosynthates (starch, cellulose, fats, proteins) and the respiration needed for the maintenance of the standing biomass. NEP or Net Ecosystem Production also accounts for the contribution of soil respiration, i.e. the re-conversion to CO2 of leaf and other litter by soil micro-flora. Finally, subtracting the losses due to disturbance and anthropogenic removals gives the Net Biome Production (NBP). Below figure shows a schematic overview of carbon fluxes.

![NPP_fluxes.jpg](https://bitbucket.org/repo/LbaLA5k/images/2754965515-NPP_fluxes.jpg)  

***Figure x: The component fluxes and processes in ecosystem productivity. GPP: Gross Primary Production, NPP: Net Primary Production, NEP: Net Ecosystem Production, NBP: Net Biome Production (Valentini, 2003)***  

### WaPOR data component  

The Net Primary Production component (NPP) is produced using the same processing chain at all resolution levels. The data are delivered on a dekadal basis at all levels, where pixel values represent the average daily net primary production for that specific dekad in gC/m<sup>2</sup>/day. In some cases, such as for agricultural purposes, it is more appropriate to measure Dry Matter Production (DMP, in kgDM/ha/day). NPP can be converted to DMP using a constant scaling factor of 0.45 gC/gDM (Ajtay et al., 1979). Therefore 1 gC/m<sup>2</sup>/day (NPP) = 22.222 kgDM/ha/day (DMP). Typical values for NPP within the region vary between 0 and 5.4 gC/m<sup>2</sup>/day (NPP), or 0 to 120 kgDM/ha/day (DMP), although higher values can occur (theoretically up to 320 kgDM/ha/day).  

***Table x:  Overview of NPP data component  

|Data component	| Unit | Range | Use | Temporal resolution|
|--|--|--|--|--|
|Net primary Production (NPP) |	gC/m<sup>2</sup>/day | 0-5.4 (typical values in region of interest)<br>0-13.5 (theoretical range) | Indicates the conversion of carbon dioxide into biomass driven by photosynthesis; Used to calculate TBP data component|dekadal|