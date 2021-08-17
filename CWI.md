>This is the start of an API that (hopefully) will be used by all weather-like mods, like; SF1, Atmos and Atmos2. 

> It is recommended to use CWI in the future for small interactions like checking for rain / snow or time. As it is aimed at being used by other weather-mods.

***Note:** This is currently WIP and might change in the future!*<br>
***Note:** Not all CWI functions might be supported by the current weather-mod!*<br>
***Note:** Most functions are inaccessible until `CWI.Init`-hook gets called!*<br>
***Tip:** To check if CWI is available, you can do `if CWI then ..`*

|Hooks                          |Description|
|-------------------------------------|--------------------|
|<nobr>![alt text][sh] CWI.Init (Added in next update!)</nobr>       |Gets called once CWI is ready.       |
|<nobr>![alt text][sh] CWI.NewWeather( [String] weathername )</nobr> |Gets called when the weather changes.|
|<nobr>![alt text][sh] CWI.NewDay</nobr>                             |Gets called when a new day starts.   |

|Function                             |Description|
|-------------------------------------|--------------------|
|<nobr>![alt text][sv] CWI.SetTime([Number])</nobr>        |Sets the time by using a number between 0 - 1440. 720 being midday and 1440/0 is midnight.|
|<nobr>![alt text][sv] CWI.SetTimeSpeed( [Number] )</nobr>   |Sets the timespeed; 1 = real time, 60 = 60x real time speed.|
|<nobr>![alt text][sh] [Number] CWI.GetTime()</nobr>       |Returns the time between 0 - 1440. 720 being midday and 1440/0 is midnight.|
|<nobr>![alt text][sh] [Number] CWI.CWI.GetTimeSpeed()</nobr>|Returns the timespeed.|
|<nobr>![alt text][sh] [Bool] CWI.IsDay()</nobr>         |Returns true if day.|
|<nobr>![alt text][sh] [Bool] CWI.IsNight()</nobr>       |Returns true if night.|
|<nobr>![alt text][sv] CWI.SetWeather( [String] weathername )</nobr>|Sets the weather.|
|<nobr>![alt text][sh] [String] CWI.GetWeather()</nobr>     |Returns the current weathername.|
|<nobr>![alt text][sh] [Table] CWI.GetWeathers()</nobr>     |Returns a list of weathers.|
|<nobr>![alt text][sh] [Bool] CWI.IsRaining()</nobr>        |Returns true if it is raining.|
|<nobr>![alt text][sh] [Bool] CWI.IsSnowing()</nobr>        |Returns true if it is snowing.|

[sv]: https://i.imgur.com/ms7VOvb.png "Server Side"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean