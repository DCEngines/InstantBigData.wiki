# InstantBigData Datasets
15GB datasets are provided on User Workstation host. Location of these datasets are:

     /Desktop/Datasets

## About Datasets 
*  **Climate Change Earth Surface Temperature Data**

   In this dataset, we have include several files:
   
   Global Land and Ocean-and-Land Temperatures (GlobalTemperatures.csv):
   * Date: starts in 1750 for average land temperature and 1850 for max and min land temperatures and global ocean and land temperatures
   * LandAverageTemperature: global average land temperature in celsius
   * LandAverageTemperatureUncertainty: the 95% confidence interval around the average
   * LandMaxTemperature: global average maximum land temperature in celsius
   * LandMaxTemperatureUncertainty: the 95% confidence interval around the maximum land temperature
   * LandMinTemperature: global average minimum land temperature in celsius
   * LandMinTemperatureUncertainty: the 95% confidence interval around the minimum land temperature
   * LandAndOceanAverageTemperature: global average land and ocean temperature in celsius
   * LandAndOceanAverageTemperatureUncertainty: the 95% confidence interval around the global average land and ocean temperature

   Other files include:
   * Global Average Land Temperature by Country (GlobalLandTemperaturesByCountry.csv)
   * Global Average Land Temperature by State (GlobalLandTemperaturesByState.csv)
   * Global Land Temperatures By Major City (GlobalLandTemperaturesByMajorCity.csv)
   * Global Land Temperatures By City (GlobalLandTemperaturesByCity.csv)
   
   The Dataset taken from this [link](https://www.kaggle.com/berkeleyearth/climate-change-earth-surface-temperature-data   )

*  **Carbon Monoxide Daily Summary**
   
   In this Dataset, we have only one file.This file will contain a daily summary record that is:

   * The aggregate of all sub-daily measurements taken at the monitor.
   * The single sample value if the monitor takes a single, daily sample (e.g., there is only one sample with a 24-hour duration). In this case, the mean and max daily sample will have the same value.
   
   
   The Dataset taken from this [link](https://www.kaggle.com/epa/carbon-monoxide)
   

*  **New York Stock Exchange**
   
   Dataset consists of following files:

   * **prices.csv:** raw, as-is daily prices. Most of data spans from 2010 to the end 2016, for companies new on stock market date range is shorter. There have been approx. 140 stock splits in that time, this set doesn't account for that.
   
   * **prices-split-adjusted.csv:** same as prices, but there have been added adjustments for splits.
   
   * **securities.csv:** general description of each company with division on sectors
   
   * **fundamentals.csv:** metrics extracted from annual SEC 10K fillings (2012-2016), should be enough to derive most of popular fundamental indicators.

   The Dataset taken from this [link](https://www.kaggle.com/dgawlik/nyse/)

* Airlines Data (2009 ASA Challenge)
  Dataset consist of airlines data from 1987 to 2008. The following are variables:
  
  | Sno. | Name | Description |
  | --- | --- | --- |
  | 1 | Year | 1987-2008 |
  | 2 | Month | 1-12 |
  | 3 |  DayofMonth | 1-31 |
  | 4 |  DayOfWeek | 1 (Monday) - 7 (Sunday) |
  | 5 | DepTime | actual departure time (local, hhmm) |
  | 6 | CRSDepTime | scheduled departure time (local, hhmm) |
  | 7 | ArrTime |	actual arrival time (local, hhmm) |
  | 8 | CRSArrTime | scheduled arrival time (local, hhmm) |
  | 9 | UniqueCarrier | unique carrier code |
  | 10 | FlightNum | flight number |
  | 11 | TailNum | plane tail number |
  | 12 | ActualElapsedTime | in minutes |
  | 13 | CRSElapsedTime | in minutes |
  | 14 | AirTime | in minutes |
  | 15 | ArrDelay | arrival delay, in minutes |
  | 16 | DepDelay | departure delay, in minutes |
  | 17 | Origin | origin IATA airport code |
  | 18 |	Dest | destination IATA airport code |
  | 19 | Distance | in miles |
  | 20 | TaxiIn | taxi in time, in minutes |
  | 21 | TaxiOut | taxi out time in minutes |
  | 22 | Cancelled | was the flight cancelled? |
  | 23 | CancellationCode | reason for cancellation (A = carrier, B = weather, C = NAS, D = security) |
  | 24 | Diverted | 1 = yes, 0 = no |
  | 25 | CarrierDelay | in minutes |
  | 26 | WeatherDelay | in minutes |
  | 27 | NASDelay | in minutes |
  | 28 | SecurityDelay | in minutes |
  | 29 | LateAircraftDelay | in minutes |
  
  The Dataset taken from this [link](http://stat-computing.org/dataexpo/2009/the-data.html)
