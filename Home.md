# Welcome

Welcome to the wiki of the WaPOR version 3 methodology.  


# WaPOR methodology 
*Version 3.0*    
*10 May 2022*  

Achieving Food Security in the future while using water resources in a sustainable manner will be a major challenge for current and future generations. Increasing population, economic growth and climate change all add to increasing pressure on available resources. Agriculture is a key water user and careful monitoring of water productivity in agriculture and exploring opportunities to increase it is required. Improving water productivity often represents the most important avenue to cope with increased water demand in agriculture. Systematic monitoring of water productivity through the use of Remote Sensing techniques can help to identify water productivity gaps and evaluate appropriate solutions to close these gaps.  

The FAO portal to monitor Water Productivity through Open access of Remotely sensed derived data (WaPOR) provides access to 13 years of continued observations over Africa and the Near East. The portal provides open access to various spatial data layers related to land and water use for agricultural production and allows for direct data queries, time series analyses, area statistics and data download of key variables to estimate water and land productivity gaps in irrigated and rain fed agriculture.  

The beta release of WaPOR was launched on 20 April 2017 covering the whole of Africa and the Near East region. WaPOR Version 1 became available starting from June 2018 and WaPOR Version 2 was launched in June 2019. Version 3 is expected to be released in January 2022. Each version of the data was improved based on extensive internal and external validation and quality assessment.
 
This document provides a detailed description of the processing chain applied for the production of the **WaPOR version 3** data components and the theory that underlies the applied methodology, used to produce version 3 of the WaPOR database at 100m (level 2) and 30m (level 3) resolution. References are included throughout the document so that additional information on specific aspects of the methodology can be found.  

## Wiki content
**[Getting started](./Getting Started)** for [Abbreviations](./Getting Started#markdown-header-abbreviations) and [Definitions](./Getting Started#markdown-header-definitions)    
**[Understanding the WaPOR pipeline](./Understanding the WaPOR pipeline)** for a general overview of the produced [WaPOR database](./Understanding the WaPOR pipeline#markdown-header-wapor database) components, the [Technical Approach](./Understanding the WaPOR pipeline#markdown-header-technical approach) to produce these components, the [WaPOR intermediate Data Components and Related Inputs](./Understanding the WaPOR pipeline#markdown-header-wapor intermediate data components and related inputs) produced and pre-processing applied, and the [Code Repository](./Understanding the WaPOR pipeline#markdown-header-code repository) with links to all relevant documentation.     
**[Intermediate data components](./Intermediate Data Components)** for detailed documentation on [Albedo](./Intermediate Data Components/Albedo), [fAPAR](./Intermediate Data Components/fAPAR), [Land Surface Temperature](./Intermediate Data Components/Land Surface Temperature), [Light Use Efficiency (LUE)](./Intermediate Data Components/Light Use Efficiency (LUE)), [NDVI ](./Intermediate Data Components/NDVI )
[Precipitation](./Intermediate Data Components/Precipitation), [Solar radiation](./Intermediate Data Components/Solar radiation), [Statics](./Intermediate Data Components/Statics) and [Weather data](./Intermediate Data Components/Weather data)    
**[Data Sources](./Data Sources)** for an overview of all input data (both model and sensor data) used to produce the (intermediate) data components: [CERES](./Data Sources/CERES), [CHIRPS](./Data Sources/CHIRPS), [Copernicus DEM](./Data Sources/Copernicus DEM), [(Ag)ERA5](./Data Sources/(Ag)ERA5), [FengYun](./Data Sources/FengYun), [GEOS-5](./Data Sources/GEOS-5), [MSG](./Data Sources/MSG), [Landsat](./Data Sources/Landsat), 
[Sentinel-2](./Data Sources/Sentinel-2), [Sentinel-3](./Data Sources/Sentinel-3) and [VIIRS](./Data Sources/VIIRS)  
**[WaPOR data components and methodology](./WaPOR data components and methodology)** described in more detail and also includes the underlying methodology as well as the scripts used: [Evapotranspiration (AETI)](./WaPOR data components and methodology/Evapotranspiration)), [Land Cover Classification (LCC)](./WaPOR data components and methodology/Land Cover Classification (LCC)), [Net Primary Productivity (NPP)](./WaPOR data components and methodology/Net Primary Productivity (NPP)), [Precipitation (PCP)](./WaPOR data components and methodology/Precipitation (PCP)), [Phenology (PHE)](./WaPOR data components and methodology/Phenology (PHE))
[Quality layers (QUAL)](./WaPOR data components and methodology/Quality layers (QUAL)), [Relative Evapotranspiration (RET)](./WaPOR data components and methodology/Relative Evapotranspiration (RET)), [Soil moisture (RSM)](./WaPOR data components and methodology/Soil moisture (RSM)), [Total Biomass Production (TBP)](./WaPOR data components and methodology/Total Biomass Production (TBP)) and [Water Productivity (WP)](./WaPOR data components and methodology/Water Productivity (WP))  
**[References](./References)** provides all literature references    
  

## Release Notes
#### 3.0 2022/05/10
•	Daily AgERA5 meteorological data replaces GEOS-5 for final processing  
•	Hourly ERA5 meteorological data replaces GEOS-5 for final processing  
•	VIIRS LST replaces MODIS LST at level 2 and complements Landsat LST at level 3  
•	Sentinel-2 replaces Proba-V at level 2 and complements Landsat at level 3  
•	Sentinel-3 LST put in place as VIIRS LST backup  
•	L2 masks updated (0.05 degree buffer for land and 0.10 degree buffer for water)   
•	Statics lwslope and lwoffset for the calculation of longwave radiation have been recalibrated using ERA5 (previous calibration based on MERRA)   
•	fAPAR coefficients adapted  
•	Albedo weights adapted  
•	Thermal sharpening approach added for L2 and L3  
•	Aerodynamic resistance calculations for soil moisture adjusted  
•	Tenacity factor in soil moisture stress calculations can be adjusted (implementation depending on testing)   

## Acknowledgements
FAO, in partnership with and with funding from the Government of the Netherlands, is currently implementing the second phase of the WaPOR programme to monitor and improve the use of water in agricultural production. This document is part of the second phase of the programme: the further improvement of the operational methodology to produce an open-access database to monitor land and water productivity (version 3).  

The original methodology was developed by the FRAME  consortium, consisting of eLEAF, VITO, ITC, University of Twente and Waterwatch foundation, commissioned by and in partnership with the Land and Water Division of FAO. Version 3 was developed by the LTA  consortium eLEAF and VITO.   

Substantial contributions to the eventual methodology were provided during the first Methodology Review workshop, held in FAO Headquarters in October 2016 and during the second beta methodology review workshop, in January 2018. Participants in these workshops were: Henk Pelgrum, Karin Viergever, Pauline Jaquot, Maurits Voogt and Steven Wonink (eLEAF), Sergio Bogazzi, Amy Davidson, Jippe Hoogeveen, Michela Marinelli, Karl Morteo, Livia Peiser, Pasquale Steduto, Erik Van Ingen (FAO), Megan Blatchford, Chris Mannaerts, Sammy Muchiri Njuki, Hamideh Nouri, Zeng Yijan (ITC), Lisa-Maria Rebelo (IWMI), Job Kleijn (Ministry of Foreign Affairs, the Netherlands), Wim Bastiaanssen, Gonzalo Espinoza, Marloes Mul and Jonna Van Opstal (UNESCO-IHE), Herman Eerens, Sven Gilliams, Laurent Tits (VITO) and Koen Verberne (Waterwatch foundation).   

FAO also received feedback from several users. Furthermore, two quality assessments were executed, one by ITC-UTwente (FAO, 2020) and one by IHE Delft (FAO, 2019).