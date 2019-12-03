## **Data Source**

The app relies mainly on two data sources:

* CDC WONDER Mortality Data
* County Health Ranking Social Determinants Data

The county health ranking data set is the aggregation of multiple data set, which will be listed below.

### CDC WONDER Mortality

The [CDC WONDER Mortality database](https://wonder.cdc.gov/) stores the detailed county-level annual reports of the number of death, death rate, population and urbanization level, grouped by causes of death. We downloaded the raw data from *Detailed Mortality*, in the form of `txt` file from the official website. Then the raw data files were fed into loaders, which will be discussed below, for further *transformation* and *imputation*.

### Community Health Rankings Sources

* [American Community Survey: 5-year Estimates](http://factfinder2.census.gov/)
* [Area Health Resource File: American Medical Association](https://data.hrsa.gov/data/download)
* [Behavioral Risk Factor Surveillance System](https://www.cdc.gov/brfss/)
* [Bureau of Labor Statistics](http://www.bls.gov/lau/tables.htm)
* [Business Analyst, Delorme map data, ESRI, & US Census Tigerline Files](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-geodatabase-file.html)
* [CDC Diabetes Interactive Atlas](https://gis.cdc.gov/grasp/diabetes/DiabetesAtlas.html)
* [US Census Population Estimates](https://www.census.gov/programs-surveys/popest.html)
* [CMS: National Provider Identification](http://download.cms.gov/nppes/NPI_Files.html)
* [Comprehensive Housing Affordability Strategy (CHAS) data](https://www.huduser.gov/portal/datasets/cp.html)
* [US Census County Business Patterns](https://www.census.gov/data/datasets/2016/econ/cbp/2016-cbp.html)
* [EDFacts](http://www2.ed.gov/about/inits/ed/edfacts/data-files/index.html)
* [Environmental Public Health Tracking Network](https://ephtracking.cdc.gov/DataExplorer/)
* [Fatality Analysis Reporting System](ftp://ftp.nhtsa.dot.gov/fars/)
* [Map the Meal Gap](https://map.feedingamerica.org/)
* [CMS: Mapping Medicare Disparities Tool](https://data.cms.gov/mapping-medicare-disparities)
* [National Center for Health Statistics: Mortality files](https://www.cdc.gov/nchs/nvss/deaths.htm)
* [National Center for Health Statistics: Natality files](https://wonder.cdc.gov/natality.html)
* [National Center for Education Statistics](http://nces.ed.gov/ccd/elsi/tableGenerator.aspx)
* [National Center for HIV/AIDS, Viral Hepatitis, STD, and TB Prevention](https://gis.cdc.gov/grasp/nchhstpatlas/main.html?value=atlas)
* [Small Area Health Insurance Estimates](https://www.census.gov/data/datasets/time-series/demo/sahie/estimates-acs.html)
* [Small Area Income and Poverty Estimates](https://www.census.gov/data/datasets/2017/demo/saipe/2017-state-and-county.html)
* [FBI: Uniform Crime Reporting](http://www.icpsr.umich.edu/icpsrweb/NACJD/series/57/studies?archive=NACJD&sortBy=7) 
* [USDA: Food Environment Atlas](https://www.ers.usda.gov/data-products/food-environment-atlas/)

#### Data Download Links

[CDC WONDER](https://wonder.cdc.gov/ucd-icd10.html)

#### Grouping Variables for Query

We group results by *State*, *County*, and *2013 Urbanization* for the table layout. Then we consider all states for analysis. We consider all genders, races, and Hispanic origin, but only for ages from *25-64*. We select years from 2000-2017 in six three-year-block (`2000-2002`, `2003-2005`, ..., `2015-2017`). We select all weekdays and places no matter if the body was autopsied. We choose four striking cause of death for our analysis, detailed below. 

#### **Cause of Death Selected**

The cause of death is selected based on the *ICD-10* code. Currently, the selected causes of deaths are: Despair (F10-F19, X40-X49, X60-X84, Y10-Y19), Cancer(C00-C97), Cardiovascular Disease(I00-I99), Assault(X85-Y09), and a high-level overview of All-Cause of Death. The primary reason for choosing these causes of deaths is: (**Insert Detailed Reasons Here**).

#### **Other Restrictions**

1. Aside from causes of death, only the records with age ranging from **25-64** are selected the reasons are as follows:
(**Insert Detailed Reasons Here**)

2. The mortality rate is grouped in three-year chunks. The main reason is to avoid missing value problems. The website suppresses death numbers under 10 for privacy.  (**Insert Detailed Reasons Here**)

### *+ County Health Ranking*

The county health ranking data set contains all the social determinants data needed in this app. Though the data set is downloaded from a single website, it is actually an aggregation of multiple data sources like *CDC Wonder*. Below are the relevant links to *County Health Ranking* official downloading page and primary sources.

#### **Download Links**

www.countyhealthrankings.org

#### **Primary Sources and Links**

* Census Population Estimates: https://www.census.gov/programs-surveys/popest.html
* American Community Survey: https://www.census.gov/programs-surveys/acs
* CDC WONDER mortality data: https://wonder.cdc.gov
* National Center for Education Statistics: https://nces.ed.gov
* Small Area Income and Poverty Estimates: https://www.census.gov/programs-surveys/saipe.html
* Small Area Health Insurance Estimates: https://www.census.gov/programs-surveys/sahie.html
* USDA Food Environment Atlas: https://www.ers.usda.gov/data-products/food-environment-atlas/
* Map the Meal Gap: https://map.feedingamerica.org
* National Center for HIV/AIDS, Viral Hepatitis, STD, and TB Prevention: https://www.cdc.gov/nchhstp/default.htm
* CDC Diabetes Interactive Atlas: https://www.cdc.gov/diabetes/atlas/countydata/atlas.html
* Behavioral Risk Factor Surveillance System: https://www.cdc.gov/brfss/index.html
* National Center for Health Statistics - Mortality Files: https://www.cdc.gov/nchs/data_access/cmf.htm
* CMS, National Provider Identification File: https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/DataDissemination