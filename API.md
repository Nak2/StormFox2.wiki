### There are two ways of interacting with SF2.
- ### CWI ( Commen Weather Interface )
>This is an API aimed for being supported by other weather-mods, like; SF1, Atmos and Atmos2. 

> It is recommended to use CWI in the future for small interactions like checking for rain / snow or time. As it is aimed at being used by other weather-mods.

***Note:** That this is currently WIP and might change in the future!*<br>
***Note:** Not all CWI functions might be supported by the current weather-mod!*<br>
***Note:** Most functions are inaccessible until `CWI.Init`-hook gets called!*<br>
***Tip:** To check if CWI is available, you can do `if CWI then ..`*

#### CWI functions:

|Hooks                          |Description|
|-------------------------------------|--------------------|
|<nobr>![alt text][sh] CWI.Init</nobr>                               |Gets called once CWI is ready.       |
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

- ### StormFox2 functions
>Unlike SF1, SF2 has been build up in subcategories, making it more organized.
E.g; `StormFox2.Weather.<X>` has all the weather functions.

> Due to StormFox 2 being more asynchronous, it is required that most additions (i.e new weather-types) are shared created on both the client and server.

***Note:** Most functions are inaccessible until `stormfox2.postinit`-hook gets called!*<br>
***Tip:** To check if StormFox2 is installed, you can do `if StormFox2 then ..`*

|Variables                                                 |Description|
|----------------------------------------------------------|--------------------|
|<nobr>![alt text][sh] [Number] StormFox2.Version</nobr>   |Version number      |

|Subcategories                        |Description|
|-------------------------------------|--------------------------------------------------------------------------------------------|
|![alt text][sh] [StormFox2.Time]                     |Time related functions.                                                     |
|![alt text][sh] [StormFox2.Temperature]              |Temperature functions.                                                      |
|![alt text][sh] StormFox2.Weather                    |Weather related functions.                                                  |
|![alt text][sh] StormFox2.Downfall                   |Downfall is particle functions like raindrops.                              |
|![alt text][sh] StormFox2.Terrain                    |Terrain are objects that change the map. I.e "snow" that change textures.   |
|![alt text][sh] StormFox2.Map                        |Map functions gives access to map-related data and functions.               |
|![alt text][sh] StormFox2.Data                       |Data holds all calculated variables that are used by effects.               |
|![alt text][sv] StormFox2.Network                    |Sets and sends the data to all clients                                      |
|![alt text][cl] StormFox2.Client                     |Contains the GetQualityNumber function.                                     |
|![alt text][cl] StormFox2.Environment                |Functions regarding the clients current environment. I.e if they're outside.|

[StormFox2.Time]: https://github.com/Nak2/StormFox2/wiki/API---Time
[StormFox2.Temperature]: https://github.com/Nak2/StormFox2/wiki/API---Temperature


[sv]: https://i.imgur.com/ms7VOvb.png "Server Side"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean

