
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

|Functions                                                                                                                              | Returns     | Description                                   |
|---------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------------------------------------------|
|<nobr>![alt text][sv] StormFox2.Time.Set( [Time-Number]&nbsp;/&nbsp;[String]&nbsp;Time )</nobr>                                        |             |Sets the time.                                            |
|<nobr>![alt text][sv] StormFox2.Time.SetSpeed( [Number]&nbsp;Speed )</nobr>                                                            |             |Sets the timespeed. 1 being RL-time. 60 being 60x RL-time.|
|<nobr>![alt text][sh] StormFox2.Time.Get( [Bool]&nbsp;NearestSecond )</nobr>                                                           |[Time-Number]|Returns the current time.                                 |
|<nobr>![alt text][cl] StormFox2.Time.GetDisplay( [Time-Number]&nbsp;Time&nbsp;=&nbsp;CurrentTime )</nobr>                              |[String]     |Returns the time using the client-settings. Useful for displays.
|<nobr>![alt text][sh] StormFox2.Time.GetSpeed()</nobr>                                                                                 |[Number]     |Returns the timespeed.1 being RL-time. 60 being 60x RL-time.|
|<nobr>![alt text][sh] StormFox2.Time.GetSeconds( [Time-Number]&nbsp;Time )</nobr>                                                      |[Number]     |Returns the second.                                       |
|<nobr>![alt text][sh] StormFox2.Time.GetMinutes( [Time-Number]&nbsp;Time )</nobr>                                                      |[Number]     |Returns the minute.                                       |
|<nobr>![alt text][sh] StormFox2.Time.GetHours( [Time-Number]&nbsp;Time&nbsp;=&nbsp;CurrentTime, [Bool]&nbsp;Use12Hour )</nobr>         |[Number]     |Returns the hour.                                         |
|<nobr>![alt text][sh] StormFox2.Time.GetAMPM( [Number]&nbsp;Time&nbsp;=&nbsp;CurrentTime )</nobr>                                      |[String]     |Returns "AM" or "PM".                                     |
|<nobr>![alt text][sh] StormFox2.Time.DeltaTime( [Number]&nbsp;Time&nbsp;=&nbsp;CurrentTime, [Number]&nbsp;Time2 )</nobr>               |[Number]     |Returns the time between two [Time-Number]'s.             |
|<nobr>![alt text][sh] StormFox2.Time.IsBetween( [Time-Number]&nbsp;FromTime, [Time-Number]&nbsp;ToTime, [Time-Number]&nbsp;Time&nbsp;=&nbsp;CurrentTime )</nobr>| [Bool] | Returns true if the time is between the two numbers.      |
|<nobr>![alt text][sh] StormFox2.Time.IsDay( [Time-Number]&nbsp;Time&nbsp;=&nbsp;CurrentTime )</nobr>                                   |[Bool]       |Returns true if time is between 6:00 and 18:00.           |
|<nobr>![alt text][sh] StormFox2.Time.IsNight( [Number]&nbsp;Time = CurrentTime )</nobr>                                                |[Bool]       |Returns true if time is between 18:00 and 6:00.           |
|<nobr>![alt text][sh] StormFox2.Time.StringToTime( [String]&nbsp;Time )</nobr>                                                         |[Time-Number]|Takes a string input and tries to convert it to a number. |
|<nobr>![alt text][sh] StormFox2.Time.TimeToString( [Time-Number]&nbsp;Time&nbsp;=&nbsp;CurrentTime, [Bool]&nbsp;Use12Hour )</nobr>     |[String]     |Returns the time as a string.                             |

[sv]: https://i.imgur.com/ms7VOvb.png "Server Side"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"

[Time-Number]: https://github.com/Nak2/StormFox2/wiki/API---Time#time-number
[Number]: https://wiki.facepunch.com/gmod/number
[String]: https://wiki.facepunch.com/gmod/string
[Table]: https://wiki.facepunch.com/gmod/table
[Bool]: https://wiki.facepunch.com/gmod/boolean
