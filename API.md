### There are two ways of interacting with SF2.
- ### CWI ( Commen Weather Interface )
>This is the start of an API that (hopefully) will be used by all weather-like mods, like; SF1, Atmos and Atmos2. 

> It is recommended to use CWI in the future for small interactions like checking for rain / snow or time. As it is aimed at being used by other time/weather-mods.

***Note:** This is still WIP, might change in the future!*<br>
#### [CWI API][CWI]

- ### StormFox2 API
>Unlike SF1, SF2 has been build up in subcategories, making it more organized.
E.g; `StormFox2.Weather.<X>` has all the weather functions.

> Due to StormFox 2 being more asynchronous, it is required that most additions (i.e new weather-types) are created on both the client and server.

***Note:** Most functions are inaccessible until `stormfox2.preinit`-hook gets called, but it is best to use `stormfox2.postinit` instead!*<br>
***Tip:** To check if StormFox2 is installed, you can do `if StormFox2 then ..`*

|Variables                                                 |Description|
|----------------------------------------------------------|--------------------|
|<nobr>![alt text][sh] StormFox2.Version</nobr>   |Version number      |

|Main Hooks                                        |Description|
|--------------------------------------------------|------------------------------------------------------------------------------------------|
|<nobr>![alt text][sh] stormfox2.preinit</nobr>    |Gets called just before stormfox2.postinit. Use this for new weather-types or heavy edits.|
|<nobr>![alt text][sh] stormfox2.postinit</nobr>   |Gets called when SF2 is done loading. Use this for interactions.                          |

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

[CWI]:https://github.com/Nak2/StormFox2/wiki/CWI
[StormFox2.Time]: https://github.com/Nak2/StormFox2/wiki/API---Time
[StormFox2.Temperature]: https://github.com/Nak2/StormFox2/wiki/API---Temperature


[sv]: https://i.imgur.com/ms7VOvb.png "Server Side"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean

