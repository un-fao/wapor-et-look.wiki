Welcome to the wiki of the WaPOR version 3 methodology.  


# WaPOR methodology 
*Version 3.0*    
*12 February 2024*  

Achieving Food Security in the future while using water resources in a sustainable manner will be a major challenge for current and future generations. Increasing population, economic growth and climate change all add to increasing pressure on available resources. Agriculture is a key water user and careful monitoring of water productivity in agriculture and exploring opportunities to increase it is required. Improving water productivity often represents the most important avenue to cope with increased water demand in agriculture. Systematic monitoring of water productivity through the use of Remote Sensing techniques can help to identify water productivity gaps and evaluate appropriate solutions to close these gaps.  

[The FAO portal to monitor Water Productivity through Open access of Remotely sensed derived data (WaPOR)](https://wapor.apps.fao.org) provides access to at least 6 years of continued observations with global coverage. The portal provides open access to various spatial data layers related to land and water use for agricultural production and allows for direct data queries, time series analyses, area statistics and data download of key variables to estimate water and land productivity gaps in irrigated and rain fed agriculture.  

The beta release of WaPOR was launched on 20 April 2017 covering the whole of Africa and the Near East region. WaPOR Version 1 became available starting from June 2018 and WaPOR Version 2 was launched in June 2019. Version 3 expanded to global coverage and was released end of 2023. Each version of the data was improved based on extensive internal and external validation and quality assessment.
 
This document provides a detailed description of the processing chain applied for the production of the **WaPOR version 3** data components and the theory that underlies the applied methodology, used to produce version 3 of the WaPOR database at 300m (level 1), 100m (level 2) and 20m (level 3) resolution. References are included throughout the document so that additional information on specific aspects of the methodology can be found.  

## Acknowledgements
[FAO](https://www.fao.org), in partnership with and with funding from the Government of the Netherlands, is currently implementing the second phase of the [WaPOR programme](https://www.fao.org/in-action/remote-sensing-for-water-productivity/en/) to monitor and improve water productivity in agriculture. This document is part of the second phase of the programme: the further improvement of the operational methodology to produce an open-access database to monitor land and water productivity (version 3 of the WaPOR database).  

The original methodology was developed by the FRAME  consortium, consisting of [eLEAF](https://eleaf.com/), [VITO](https://vito.be), [ITC](https://www.itc.nl/), [University of Twente](https://www.utwente.nl/) and [Waterwatch foundation](https://waterwatchfoundation.com/), commissioned by and in partnership with the [Land and Water Division of FAO](https://www.fao.org/land-water). The publication describing Version 2 of the methodology is available [here](https://www.fao.org/3/ca9894en/CA9894EN.pdf).  

Version 3 was developed in the framework of a Long Term Agreement (2020-2022) with FAO consortium members [eLEAF](https://eleaf.com/) and [VITO](https://vito.be). The data is being produced by eLEAF under a Long Term Agreement with FAO (2023 and onwards).  

Substantial contributions to the methodology updates were provided during several methodology review meetings by experts including from the [FAO](https://www.fao.org), [IHE Delft](https://www.un-ihe.org), [IWMI](https://www.iwmi.cgiar.org/), [ITC](https://www.itc.nl/)-[UTwente](https://www.utwente.nl/), [eLEAF](https://eleaf.com/) and [VITO](https://vito.be).   

FAO also received feedback from several users of WaPOR database in project countries. Furthermore, two quality assessments were executed, one by ITC-UTwente ([FAO, 2020](https://www.fao.org/3/cb2208en/cb2208en.pdf)) and one by IHE Delft ([FAO, 2019](https://www.fao.org/3/ca4895en/CA4895EN.pdf)).  