
If you want to display the current temperature on the client, you can make a function like so:
```Lua
local function GetTemp()
	return StormFox2.Temperature.GetDisplay() .. StormFox2.Temperature.GetDisplaySymbol()
end
```

***Note:** Temperature is represented internally in C°.*

|Functions                                                                                                                  | Returns     | Description         |
|---------------------------------------------------------------------------------------------------------------------------|-------------|---------------------|
|<nobr>![alt text][sv] StormFox2.Temperature.Set( [Number]&nbsp;Celsius, [Number]&nbsp;LerpTime&nbsp;=&nbsp;0 )</nobr>      |             |Sets the temperature.|
|<nobr>![alt text][sh] StormFox2.Temperature.Get( [String]&nbsp;Type&nbsp;=&nbsp;"celsius" )</nobr>                         |[Number]     |Returns the current temperature.|
|<nobr>![alt text][cl] StormFox2.Temperature.GetDisplay( [Number]&nbsp;Celcius&nbsp;=&nbsp;CurrentTemperature )</nobr>      |[Number]     |Converts the given or current temperature to the type the client use. Useful for displays. |
|<nobr>![alt text][cl] StormFox2.Temperature.GetDisplaySymbol()</nobr>                                                      |[String]     |Returns the temperature-type symbol the client use.|
|<nobr>![alt text][cl] StormFox2.Temperature.GetDisplayType()</nobr>                                                        |[String]     |Returns the temperature-type the client use. |
|<nobr>![alt text][sh] StormFox2.Temperature.GetTypes()</nobr>                                                              |[Table]      |Returns all temperature types. |
|<nobr>![alt text][sh] StormFox2.Temperature.Convert( [String]&nbsp;From&nbsp;=&nbsp;"celsius", [String]&nbsp;To&nbsp;=&nbsp;"celsius", [Number]&nbsp;Number )</nobr>|[Number]     | Converts the given temperature. |


[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean
