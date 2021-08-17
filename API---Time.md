## 

### Time-Number
Time is represented as a [Number] between 0 and 1440.
|Number    |Time                       |
|----------|---------------------------|
| 0 / 1440 | Midnight ( 0:00 / 24:00 ) |
| 360      | Sunrise  ( 6:00 )         |
| 720      | Midday   ( 12:00 )        |
| 1080     | Sunset   ( 18:00 )        |

***Note:** Visually; sunrise and sunset might change depending on settings. Consider using `StormFox2.Sky.GetStamp()` or `StormFox2.Sun.IsUp()` instead.*<br>

|Hooks                                                           |Description                                                      |
|----------------------------------------------------------------|-----------------------------------------------------------------|
|<nobr>![alt text][sh] StormFox2.Time.Set</nobr>                 |Gets called when the time gets set.                              |
|<nobr>![alt text][sh] StormFox2.Time.NextDay( [Number] DaysPast )</nobr>|Gets called when the day changes. DaysPast is usually 1. |

|Functions                                                                       |Description                                               |
|--------------------------------------------------------------------------------|----------------------------------------------------------|
|<nobr>![alt text][sv] StormFox2.Time.Set( [Number] )</nobr>                     |Sets the time.                                            |
|<nobr>![alt text][sh] StormFox2.Time.SetSpeed( [Number] )</nobr>                |Sets the timespeed. 1 being RL-time. 60 being 60x RL-time.|
|<nobr>![alt text][cl] [String] StormFox2.Time.GetDisplay( [Number] = CurrentTime )</nobr>|Returns the time using the client-settings. Useful for displays. |
|<nobr>![alt text][sh] [Number] StormFox2.Time.Get( [Bool] NearestSecond )</nobr>|Returns the current time.                                 |
|<nobr>![alt text][sh] [Number] StormFox2.Time.StringToTime( [String] )</nobr>   |Takes a string input and tries to convert it to a number. |
|<nobr>![alt text][sh] [String] StormFox2.Time.TimeToString( [Number] = CurrentTime, [bool] UseAMPM= false )</nobr>   |Returns the time as a string.|
|<nobr>![alt text][sh] [Number] StormFox2.Time.StringToTime( [String] )</nobr>     |Takes a string input and tries to convert it to a number. |
|<nobr>![alt text][sh] [Number] StormFox2.Time.GetSpeed()</nobr>                 |Returns the current time-speed.                           |
|<nobr>![alt text][sh] [Bool] StormFox2.Time.IsDay ( [Number] = CurrentTime )</nobr>|Returns true if the sun is up.                          |
|<nobr>![alt text][sh] [Bool] StormFox2.Time.IsNight( [Number] = CurrentTime )</nobr>|Returns true if the sun is down.                      |
|<nobr>![alt text][sh] [Bool] StormFox2.Time.IsBetween(</nobr> [Number]&nbsp;From, [Number]&nbsp;To, [Number]&nbsp;=&nbsp;CurrentTime )|Returns true if the time is between the two numbers.|
|<nobr>![alt text][sh] [Bool] StormFox2.Time.DeltaTime( [Number] From, [Number] To )</nobr>|Returns the amount of time between the two numbers.|

[sv]: https://i.imgur.com/ms7VOvb.png "Server Side"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean
