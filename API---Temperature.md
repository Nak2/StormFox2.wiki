
If you want to display the current temperature on the client, you can make a function like so:
```Lua
local function GetTemp()
	return StormFox2.Temperature.GetDisplay() .. StormFox2.Temperature.GetDisplaySymbol()
end
```

***Note:** Temperature is represented internally in C°.*

|Functions                           |Description                                                  |
|--------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
|<nobr>![alt text][sv] StormFox2.Temperature.Set( [Number] Celsius, [Number] LerpTime = 0 )</nobr> |Sets the temperature.                                                                               |
|<nobr>![alt text][sh] [Number] StormFox2.Temperature.Get( [String] Type = "celsius" )</nobr>      |Returns the current temperature.                                                                    |
|<nobr>![alt text][sh] [Table] StormFox2.Temperature.GetTypes()</nobr>                             |Returns all temperature types.                                                                      |
|<nobr>![alt text][sh] [Number] StormFox2.Temperature.Convert( [String]&nbsp;From&nbsp;=&nbsp;"celsius", [String]&nbsp;To&nbsp;=&nbsp;"celsius", [Number] Temperature )</nobr>                          |Converts the given temperature.         |
|<nobr>![alt text][cl] [String] StormFox2.Temperature.GetDisplayType()</nobr>                               |Returns the temperature-type the client use.                                               |
|<nobr>![alt text][cl] [Number] StormFox2.Temperature.GetDisplay( [Number] = CurrentTemperature )</nobr>    |Converts the given temperature to the temperature-type the client use. Useful for displays.|
|<nobr>![alt text][cl] [String] StormFox2.Temperature.GetDisplaySymbol()</nobr>                             |Returns the temperature-type symbol the client use.                                        |


[sv]: https://i.imgur.com/ms7VOvb.png "Server Side"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean
