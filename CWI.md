>This is the start of an API that (hopefully) will be used by all weather-like mods, like; SF1, Atmos and Atmos2. 

> It is recommended to use CWI in the future for small interactions like checking for rain / snow or time. As it is aimed at being used by other weather-mods.

***Note:** This is currently WIP and might change in the future!*<br>
***Note:** Not all CWI functions might be supported by the current weather-mod!*<br>
***Note:** Most functions are inaccessible until `CWI.Init`-hook gets called!*<br>
***Tip:** To check if CWI is available, you can do `if CWI then ..`*

### Time-Number
Time is represented as a [Number] between 0 and 1440.
|Number    |Time                       |
|----------|---------------------------|
| 0 / 1440 | Midnight ( 0:00 / 24:00 ) |
| 360      | Sunrise  ( 6:00 )         |
| 720      | Midday   ( 12:00 )        |
| 1080     | Sunset   ( 18:00 )        |

|Hooks                          |Description|
|-------------------------------------|--------------------|
|<nobr>![alt text][sh] CWI.Init (Added in next update!)</nobr>       |Gets called once CWI is ready.       |
|<nobr>![alt text][sh] CWI.NewWeather( [String] weathername )</nobr> |Gets called when the weather changes.|
|<nobr>![alt text][sh] CWI.NewDay</nobr>                             |Gets called when a new day starts.   |


|Functions                                                                   | Returns     | Description |
|----------------------------------------------------------------------------|-------------|-------------|
|<nobr>![alt text][sh] CWI.SetTime( [Time-Number]&nbsp;Time )</nobr>         |             |Sets the time by using a number between 0 - 1440. 720 being midday and 1440/0 is midnight.|
|<nobr>![alt text][sh] CWI.GetTime( [Bool]&nbsp;NearestSecond )</nobr>       |[Time-Number]|Returns the time.|
|<nobr>![alt text][sh] CWI.GetHours( [Bool]&nbsp;Use12Hour )</nobr>          |[Number]     |Returns the current hours.|
|<nobr>![alt text][sh] CWI.GetMinutes()</nobr>                               |[Number]     |Returns the current minutes.|
|<nobr>![alt text][sh] CWI.GetSeconds()</nobr>                               |[Number]     |Returns the current seconds.|
|<nobr>![alt text][sh] CWI.IsDay()</nobr>                                    |[Bool]       |Returns true if it is day.  |
|<nobr>![alt text][sh] CWI.IsNight()</nobr>                                  |[Bool]       |Returns true if it is night.|
|<nobr>![alt text][sh] CWI.SetTimeSpeed( [Number]&nbsp;Speed )</nobr>        |[Number]     |Sets the timespeed; 1 = real time, 60 = 60x real time speed.|
|<nobr>![alt text][sh] CWI.GetTimeSpeed()</nobr>                             |[Number]     |Returns the timespeed.|
|<nobr>![alt text][sh] CWI.TimeToString( [Bool]&nbsp;Use12Hour )</nobr>      |[String]     |Returns the current time as a string.|
|<nobr>![alt text][sh] CWI.SetWeather( [String]&nbsp;WeatherName  )</nobr>   |             |Sets the weather.|
|<nobr>![alt text][sh] CWI.GetWeather()</nobr>                               |[String]     |Returns the current weather.|
|<nobr>![alt text][sh] CWI.GetWeathers()</nobr>                              |[Table]      |Returns a list of weathers.     |
|<nobr>![alt text][sh] CWI.IsRaining()</nobr>                                |[Bool]       |Returns true if it is raining.  |
|<nobr>![alt text][sh] CWI.IsSnowing()</nobr>                                |[Bool]       |Returns true if it is snowing.  |

[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Time-Number]: https://github.com/Nak2/StormFox2/wiki/CWI#time-number
[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean