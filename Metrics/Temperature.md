---
TEMPERATURE
---
## Background/Rationale
Temperature criteria have been developed to protect various species and life stages of salmonids (U.S. EPA 2003).  Maximum temperatures, which typically occur in the summer, have the most potential impact on salmonids (U.S. EPA 2003).  Criteria based on weekly maximum temperatures (7dAM) are the basis of water quality standards implemented by the Environmental Protection Agency (EPA) as well as many other state and federal agencies (IDEQ, ODEQ 2008, U.S. EPA 2003, WDE).  Weekly maximum temperature rolling averages are used because they fluctuate less, and represent a longer time frame than daily statistics (ODEQ 2008).


## Methods
>Temperature loggers are installed at each CHaMP site and collect hourly temperature measurements. After download, the temperature information is then uploaded to www.champmonitoring.org where it goes through a data quality assurance process to identify anomalies and errors (Figure 1). Data that pass the QA process are included in metric calculations while erroneous data is rejected and excluded from metric calculations.
  
>![](http://i.imgur.com/cs2Xca6.png)
> **Figure 1.** Example of the CHaMP temperature QA interface. Green lines indicate passed data, yellow lines indicate flagged anomalous data, and red indicates rejected data. The blue line indicates temperature readings at a nearby site from which comparisons can be made.



## Metrics

### Temperature Threshold Metrics
>Threshold metrics are based on a temperature threshold. When weekly maximum temperatures (7dAM) values exceed this threshold, they are tabulated.  Values of 0 are desirable, indicating a threshold was met throughout the summer time frame and that the associated fish species and life stages were protected.

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|7dAM days >12°C (53.6°F)|7dAMGtr12|Number of Days Exceeded	|Temperature|Aux|
|7dAM days >13°C (55.4°F)|7dAMGtr13  |Number of Days Exceeded	|Temperature|Aux|
|7dAM days >16°C (60.8°F)|7dAMGtr16|Number of Days Exceeded	|Temperature|Aux|
|7dAM days >18°C (64.4°F)|7dAMGtr18  |Number of Days Exceeded	|Temperature|Aux|
|7dAM days >20°C (68.0°F))|7dAMGtr20|Number of Days Exceeded	|Temperature|Aux|
|7dAM days >22°C (71.6°F)|7dAMGtr22  |Number of Days Exceeded	|Temperature|Aux|

#### Protocol Years
>2011-Present

#### Definitions
>##### 7dAM days >12°C (53.6°F)  
>Number of 7-day average of daily maximum (7dAM) values between July 15th and August 31st that are greater than 12°C. Relates to bull trout spawning and juvenile rearing. Natural thermal regime and appropriate spawning and incubation temperatures are protected.
>##### 7dAM days >13°C (55.4°F)  
>Number of 7-day average of daily maximum (7dAM) values between July 15th and August 31st that are greater than 13°C. Waters that are or could be used for salmon and steelhead spawning, egg incubation, and fry emergence.
>##### 7dAM days >16°C (60.8°F)  
>Number of 7-day average of daily maximum (7dAM) values between July 15th and August 31st that are greater than 16°C.  Relates to suitability as core cold water habitat. Waters that are expected to maintain temperatures within the range generally considered optimal for salmon and steelhead rearing, or that are suitable for Bull Trout migration, foraging and sub-adult rearing that occurs during the summer.
>##### 7dAM days >18°C (64.4°F)  
>Number of 7-day average of daily maximum (7dAM) values between July 15th and August 31st that are greater than 18°C. Relates to salmon and trout rearing and migration. Thermally suitable rearing habitat for salmon, steelhead, rainbow trout, and cutthroat trout.
>##### 7dAM days >20°C (68.0°F)  
>Number of 7-day average of daily maximum (7dAM) values between July 15th and August 31st that are greater than 20°C. Relates to salmon and steelhead migration. Applies to waters predominately used for salmon and steelhead migration during the summer and having little or no anadromous salmonid rearing in the months of July and August.  
>##### 7dAM days >22°C (71.6°F)  
Number of 7-day average of daily maximum (7dAM) values between July 15th and August 31st that are greater than 22°C. Indicates if temperatures create a thermal barrier to salmonid migration. Exceedance of this threshold suggests a thermal barrier to adult salmonid migration, and temperatures which may limit salmonid distribution (WDE).

#### Calculations
>##### 7dAM days >12°C (53.6°F)
Count(7dAM > 12)<sub>July 15-August 31<sub>
>##### 7dAM days >13°C (55.4°F)
Count(7dAM > 13)<sub>July 15-August 31<sub>
>##### 7dAM days >16°C (60.8°F)
Count(7dAM > 16)<sub>July 15-August 31<sub>
>##### 7dAM days >18°C (64.4°F)
Count(7dAM > 18)<sub>July 15-August 31<sub>
>##### 7dAM days >20°C (68.0°F)
Count(7dAM > 20)<sub>July 15-August 31<sub> 
>##### 7dAM days >22°C (71.6°F)
Count(7dAM > 22)<sub>July 15-August 31<sub>

### Summer Stream Temperature Conditions

>The following metrics also summarize summer stream temperature conditions from July 15th - August 31. 

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|SummerHourlyAverageTemp|AvgHourly|°C	|Temperature|Aux|
|SummerHourlyMaxTemp|MaxHourly  |°C	|Temperature|Aux|
|Maximum 7-day Average Maximum|Max7dAM|°C	|Temperature|Aux|

#### Protocol Years
>2011-Present

#### Definitions
>##### SummerHourlyAverageTemp  
Average of all hourly temperature measurements recorded July 15 - August 31.
>##### SummerHourlyMaxTemp  
Highest hourly temperature measurement recorded July 15th - August 31st.
>##### Maximum 7-day Average Maximum  
Highest 7-day average of daily maximum (7dAM) value between July 15 - August 31.

#### Calculations
>##### SummerHourlyAverageTemp
Average(Temperature <sub>Hourly</sub>) <sub>July 15-August 31<sub>
>##### SummerHourlyMaxTemp  
Max(Temperature <sub>Hourly</sub>) <sub>July 15-August 31<sub>
>##### Maximum 7-day Average Maximum  
Max(7dAM > 16)<sub>July 21-August 31<sub>

## Metric Notes  
>Following procedures outlined by the Oregon DEQ, 7dAM values summarize 7 consecutive days of data and are reported on the 7th day (ODEQ 2008). Values based on less than 7 days are not examined for a time frame of interest. This means that 7dAM values for July 15 - July 20 are not evaluated because they incorporate values prior to July 15th. The first 7dAM value evaluated by threshold metrics is July 21st, which summarizes data from July 15 - July 21.  July 15 - August 31 is a 48 day time frame, so the maximum number of 7dAM values that can potentially exceed a given threshold is 42.

>Stream temperature metrics should be interpreted carefully.  Incomplete data should be scrutinized, and removed for some analyses to prevent false conclusions.  July 15th – August 31st is a 48 day time frame, so records having a ‘SummerHourCount’ less than 1152 are incomplete (48 days * 24 hours = 1152 hours).  Temperature thresholds are based on literature, but there is not complete consensus.   For example, some agencies use a threshold of 13ºC instead of 12º, for Bull Trout (IDEQ).  The first five 7dAM threshold metrics listed above were adopted from the Oregon DEQ, however that agency uses a different time frame to describe summer (June 1st – September 30th).  The Salmon and Steelhead spawning metric should be used to evaluate spawning periods, which may occur outside the reported time frame.   The 7dAM>22 metric is reported by PIBO for this same time frame, and the State of Washington Department of Ecology also uses a threshold of 22ºC; they use daily, rather than 7dAM values however.   Adherence to a threshold does not indicate that a site hosts a particular fish species.  Naming conventions for temperature metrics differ among agencies.   For example, rather than using the acronym ‘7dAM’, Washington Department of Ecology uses ‘7-DAD’, while the Idaho Department of Environmental Quality (DEQ) and PIBO use ‘WMT’ to describe the same metrics.  The metrics ‘Summer Hourly Average Temp’, ‘Summer Hourly Max Temp’, and ‘Max7dAM’ are reported by PIBO for the same time frame using different names (‘AvgTemp’, ‘MDMT’, and ‘MWMT’). 

## References

>Idaho Department of Environmental Quality. “Temperature”. Idaho Department of Environmental Quality. (Online). Available at: [http://www.deq.idaho.gov/water-quality/surface-water/temperature.aspx](http://www.deq.idaho.gov/water-quality/surface-water/temperature.aspx). (March, 2015).

>Oregon Department of Environmental Quality. 2008. “Temperature Water Quality Standard Implementation – A DEQ Internal Management Directive”. OAR 340-041. Oregon Department of Environmental Quality, Portland, OR.

>State of Washington Department of Ecology. “Designated Uses and Criteria”. State of Washington Department of Ecology. (Online). Available at: [http://www.ecy.wa.gov/programs/wq/swqs/criteria-freshwater/wac173201a_200-temp.html](http://www.ecy.wa.gov/programs/wq/swqs/criteria-freshwater/wac173201a_200-temp.html). (March, 2015).

>U.S. Environmental Protection Agency. 2003. “EPA Region 10 Guidance for Pacific Northwest State and Tribal Temperature Water Quality Standards”. EPA 910-B-03-002. Region 10 Office of Water, Seattle, WA.