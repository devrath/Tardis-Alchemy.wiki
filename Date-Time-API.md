<div align="center">

| `Contents` |
| ---------- |
| [`LocalDate`](https://github.com/devrath/Tardis-Alchemy/wiki/Date-Time-API#localdate) |
| [`LocalTime`](https://github.com/devrath/Tardis-Alchemy/wiki/Date-Time-API#localtime) |
| [`LocalDateTime`](https://github.com/devrath/Tardis-Alchemy/wiki/Date-Time-API#localdatetime) |
| [`ZonedDateTime`](https://github.com/devrath/Tardis-Alchemy/wiki/Date-Time-API#zoneddatetime) |

</div>

# `LocalDate`

### `LocalDate formatting options`

| Pattern           | Description                           | Example Output |
|-------------------|---------------------------------------|----------------|
| `yyyy-MM-dd`      | ISO standard date (year-month-day)    | 2024-10-05     |
| `dd-MM-yyyy`      | Day-Month-Year                        | 05-10-2024     |
| `MM/dd/yyyy`      | US format (month/day/year)            | 10/05/2024     |
| `dd/MM/yyyy`      | European format (day/month/year)      | 05/10/2024     |
| `MMMM dd, yyyy`   | Full month name, day, and year        | October 05, 2024 |
| `E, MMM dd yyyy`  | Abbreviated day, month, and year      | Sat, Oct 05 2024 |
| `EEE, MMM dd, yyyy`| Abbreviated day, full month, and year| Sat, October 05, 2024 |
| `dd MMMM, yyyy`   | Day, full month name, and year        | 05 October, 2024 |
| `yyyy.MM.dd`      | ISO alternative (period separated)    | 2024.10.05     |
| `yyyy/MM/dd`      | Slash separated year/month/day        | 2024/10/05     |
| `dd-MM-yy`        | Short year format (two digits)        | 05-10-24       |
| `EEEE, MMMM dd, yyyy`| Full day name, month name, and year| Saturday, October 05, 2024 |
| `dd/MMM/yyyy`     | Day, abbreviated month, and year      | 05/Oct/2024    |
| `yy/MM/dd`        | Short year with slashes              | 24/10/05       |



### Using `LocalDate.now()`
* Here we can get the exciting current date from the device.
* We can also get specific date information from the device.

| **Description** | **Code**                              | **Result**               |
|-----------------|---------------------------------------|--------------------------|
| Full Form       | `LocalDate.now()`                     |       2024-10-05         |
| Year            | `LocalDate.now().year`                |         2024             |
| Month Value     | `LocalDate.now().monthValue`          |          10              |
| Day of Month    | `LocalDate.now().dayOfMonth`.         |          5               |
| Day of Year     | `LocalDate.now().dayOfYear`           |         279              | 
| Day of Week     | `LocalDate.now().dayOfWeek`           |        SATURDAY          |
| Month           | `LocalDate.now().month`               |        OCTOBER           |

### `Adding` and `Subtracting` Time
```kotlin
val date = LocalDate.now()

// Subtracting time
val previousYear = date.minusYears(1)
val previousMonth = date.minusMonths(1)
val previousDay = date.minusDays(1)

Log.d(tag_name, "Previous Year:--> $previousYear") // 2023-10-05
Log.d(tag_name, "Previous Month:--> $previousMonth") // 2024-09-05
Log.d(tag_name, "Previous Day:--> $previousDay") // 2024-10-04
```

### `Comparing Dates`
```kotlin
val date1 = LocalDate.of(2024, 10, 5)
val date2 = LocalDate.of(2023, 10, 5)

val isAfter = date1.isAfter(date2)
val isBefore = date1.isBefore(date2)
val isEqual = date1 == date2

Log.d(tag_name, "Is date1 after date2?:--> $isAfter") // true
Log.d(tag_name, "Is date1 before date2?:--> $isBefore") // false
Log.d(tag_name, "Are date1 and date2 equal?:--> $isEqual") // false
```

### `Formatting Dates`
```kotlin
import java.time.format.DateTimeFormatter

val date = LocalDate.now()
val formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy")
val formattedDate = date.format(formatter)

Log.d(tag_name, "Formatted Date:--> $formattedDate") // 05-10-2024
```

### `Parsing a String to LocalDate`
* I have given a date value in string format and I need to parse to a different date
* We use `DateTimeFormatter` to specify the pattern 
* Then use `LocalDate.parse` and pass the date string and the formatter to get the resultant formatted date
```kotlin
val dateString = "05-10-2024"
val formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy")
val parsedDate = LocalDate.parse(dateString, formatter)

Log.d(tag_name, "Parsed Date:--> $parsedDate") // 2024-10-05
```


# `LocalTime`

### `LocalTime formatting options`
| Pattern           | Description                       | Example Output |
|-------------------|-----------------------------------|----------------|
| `HH:mm:ss`        | 24-hour format (hours:minutes:seconds) | 14:45:30       |
| `hh:mm a`         | 12-hour format with AM/PM         | 02:45 PM       |
| `HH:mm`           | 24-hour format (hours:minutes)    | 14:45          |
| `hh:mm:ss a`      | 12-hour format with seconds and AM/PM | 02:45:30 PM  |
| `hh:mm:ss.SSS a`  | 12-hour format with milliseconds and AM/PM | 02:45:30.123 PM |
| `HH:mm:ss.SSS`    | 24-hour format with milliseconds  | 14:45:30.123   |
| `HH:mm:ss.SSSSSS` | 24-hour format with microseconds  | 14:45:30.123456 |
| `hh:mm:ss.SSSSSS a`| 12-hour format with microseconds and AM/PM | 02:45:30.123456 PM |
| `HH:mm:ss:SSSSSSSSS` | 24-hour format with nanoseconds | 14:45:30:123456789 |
| `hh:mm:ss.SSSSSSSSS a` | 12-hour format with nanoseconds and AM/PM | 02:45:30.123456789 PM |
| `HH:mm:ss:SSSS`   | 24-hour format with fractional seconds | 14:45:30.1234  |
| `hh:mm:ss:SSSS a` | 12-hour format with fractional seconds and AM/PM | 02:45:30.1234 PM |
| `H:mm`            | 24-hour format without leading zero | 9:45           |
| `h:mm a`          | 12-hour format without leading zero and AM/PM | 9:45 AM        |
| `kk:mm`           | 24-hour format with 1-24 hours    | 14:45          |
| `K:mm a`          | 12-hour format (0-11 hours) with AM/PM | 2:45 PM       |
```

### `Current Time and Formatting`
```kotlin
import java.time.LocalTime
import java.time.format.DateTimeFormatter

val time = LocalTime.now()

// Basic time format (24-hour format)
val timeFormatted = time.format(DateTimeFormatter.ofPattern("HH:mm:ss"))
Log.d(tag_name, "Current Time (24-Hour):--> $timeFormatted") // e.g., 14:45:30

// 12-hour time format with AM/PM
val time12Hour = time.format(DateTimeFormatter.ofPattern("hh:mm a"))
Log.d(tag_name, "Current Time (12-Hour AM/PM):--> $time12Hour") // e.g., 02:45 PM
```

### `Adding and Subtracting Time`

```kotlin
val time = LocalTime.now()

val plusTwoHours = time.plusHours(2)
val minusThirtyMinutes = time.minusMinutes(30)
val plusSeconds = time.plusSeconds(120)

Log.d(tag_name, "Time +2 Hours:--> $plusTwoHours") // e.g., 16:45:30
Log.d(tag_name, "Time -30 Minutes:--> $minusThirtyMinutes") // e.g., 14:15:30
Log.d(tag_name, "Time +120 Seconds:--> $plusSeconds") // e.g., 14:47:30
```

### `Comparing Times`

```kotlin
val earlierTime = LocalTime.of(9, 30)
val laterTime = LocalTime.of(14, 45)

val isEarlier = earlierTime.isBefore(laterTime)
val isLater = earlierTime.isAfter(laterTime)

Log.d(tag_name, "Is Earlier Time Before Later Time?:--> $isEarlier") // true
Log.d(tag_name, "Is Earlier Time After Later Time?:--> $isLater") // false
```

### `Getting Specific Parts of the Time`

```kotlin
val currentHour = time.hour
val currentMinute = time.minute
val currentSecond = time.second
val currentNano = time.nano

Log.d(tag_name, "Hour:--> $currentHour") // e.g., 14
Log.d(tag_name, "Minute:--> $currentMinute") // e.g., 45
Log.d(tag_name, "Second:--> $currentSecond") // e.g., 30
Log.d(tag_name, "Nanosecond:--> $currentNano") // e.g., 123456789
```

### `Parsing a String to LocalTime`

```kotlin
val timeString = "14:30:45"
val parsedTime = LocalTime.parse(timeString, DateTimeFormatter.ofPattern("HH:mm:ss"))

Log.d(tag_name, "Parsed Time:--> $parsedTime") // 14:30:45
```

### `Midnight and Noon Time Constants`

```kotlin
val midnight = LocalTime.MIDNIGHT
val noon = LocalTime.NOON

Log.d(tag_name, "Midnight:--> $midnight") // 00:00
Log.d(tag_name, "Noon:--> $noon") // 12:00
```

### `Creating Specific Times`

```kotlin
val specificTime = LocalTime.of(9, 30, 15) // 9:30:15 AM
val specificTimeWithNano = LocalTime.of(9, 30, 15, 123456789) // 9:30:15.123456789 AM

Log.d(tag_name, "Specific Time:--> $specificTime") // 09:30:15
Log.d(tag_name, "Specific Time with Nanoseconds:--> $specificTimeWithNano") // 09:30:15.123456789
```

### `Calculating Duration Between Two Times`

```koltin
import java.time.Duration

val earlierTime = LocalTime.of(9, 30)
val laterTime = LocalTime.of(14, 45)

val duration = Duration.between(earlierTime, laterTime)

val hoursBetween = duration.toHours()
val minutesBetween = duration.toMinutes()

Log.d(tag_name, "Duration Between (Hours):--> $hoursBetween") // e.g., 5
Log.d(tag_name, "Duration Between (Minutes):--> $minutesBetween") // e.g., 315
```


### `Checking if Time is Before/After Current Time`

```kotlin
val targetTime = LocalTime.of(12, 0)
val isBeforeNow = targetTime.isBefore(time)
val isAfterNow = targetTime.isAfter(time)

Log.d(tag_name, "Is Target Time Before Now?:--> $isBeforeNow") // true or false
Log.d(tag_name, "Is Target Time After Now?:--> $isAfterNow") // true or false
```

# `LocalDateTime`

### `LocalDateTime formatting options`

| Pattern                      | Description                                    | Example Output           |
|------------------------------|------------------------------------------------|--------------------------|
| `yyyy-MM-dd HH:mm:ss`         | ISO date with 24-hour time (hours:minutes:seconds) | 2024-10-05 14:45:30      |
| `dd-MM-yyyy HH:mm:ss`         | European format date with 24-hour time         | 05-10-2024 14:45:30      |
| `MM/dd/yyyy hh:mm a`          | US format date with 12-hour time and AM/PM     | 10/05/2024 02:45 PM      |
| `dd/MM/yyyy hh:mm:ss a`       | European date with 12-hour time and AM/PM      | 05/10/2024 02:45:30 PM   |
| `EEEE, MMM dd, yyyy HH:mm:ss` | Full day name, abbreviated month, and full time | Saturday, Oct 05, 2024 14:45:30 |
| `yyyy/MM/dd HH:mm`            | ISO date with 24-hour time (hours:minutes)     | 2024/10/05 14:45         |
| `yyyy-MM-dd'T'HH:mm:ss`       | ISO standard datetime with T separator         | 2024-10-05T14:45:30      |
| `MMMM dd, yyyy hh:mm a`       | Full month name, day, year with 12-hour time   | October 05, 2024 02:45 PM|
| `yyyy.MM.dd HH:mm:ss`         | ISO date with period separator and 24-hour time| 2024.10.05 14:45:30      |
| `dd-MM-yy HH:mm`              | Short year date with 24-hour time              | 05-10-24 14:45           |
| `yyyy-MM-dd HH:mm:ss.SSS`     | Date with milliseconds                        | 2024-10-05 14:45:30.123  |
| `yyyy-MM-dd hh:mm:ss a`       | ISO date with 12-hour time and AM/PM           | 2024-10-05 02:45:30 PM   |
| `dd MMMM yyyy, HH:mm:ss`      | Day full month name year, 24-hour time         | 05 October 2024, 14:45:30|
| `EEEE, MMM dd yyyy, hh:mm a`  | Full day name, abbreviated month, 12-hour time with AM/PM | Saturday, Oct 05 2024, 02:45 PM |
| `yyyy-MM-dd HH:mm:ss:SSSS`    | Date and 24-hour time with fractional seconds  | 2024-10-05 14:45:30.1234 |


### `Getting the Current Date and Time`

```kotlin
import java.time.LocalDateTime

val currentDateTime = LocalDateTime.now()
println("Current DateTime: $currentDateTime")
// Current DateTime: 2024-10-05T14:23:45.123
```

### `Formatting DateTime`

```kotlin
import java.time.LocalDateTime
import java.time.format.DateTimeFormatter

val currentDateTime = LocalDateTime.now()
val formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss")
val formattedDateTime = currentDateTime.format(formatter)
println("Formatted DateTime: $formattedDateTime")
// Formatted DateTime: 2024-10-05 14:23:45
```

### `Comparing Dates`

```kotlin
import java.time.LocalDateTime

val currentDateTime = LocalDateTime.now()
val anotherDateTime = LocalDateTime.of(2023, 12, 31, 23, 59)

if (currentDateTime.isAfter(anotherDateTime)) {
    println("The current date is after the target date.")
} else {
    println("The current date is before or the same as the target date.")
}
// The current date is after the target date.
```

### `Adding or Subtracting Time`

```kotlin
import java.time.LocalDateTime

val currentDateTime = LocalDateTime.now()

// Add 2 days
val futureDateTime = currentDateTime.plusDays(2)

// Subtract 3 hours
val pastDateTime = currentDateTime.minusHours(3)

println("Current: $currentDateTime")
println("Future: $futureDateTime")
println("Past: $pastDateTime")
// Current: 2024-10-05T14:23:45.123
// Future: 2024-10-07T14:23:45.123
// Past: 2024-10-05T11:23:45.123
```

### `Converting to LocalDate or LocalTime`

```kotlin
import java.time.LocalDateTime

val currentDateTime = LocalDateTime.now()
val currentDate = currentDateTime.toLocalDate()
val currentTime = currentDateTime.toLocalTime()

println("Current Date: $currentDate")
println("Current Time: $currentTime")
// Current Date: 2024-10-05
// Current Time: 14:23:45.123
```

# `ZonedDateTime`

### `Getting Current Date and Time with Time Zone`
```kotlin
import java.time.ZonedDateTime

val currentZonedDateTime = ZonedDateTime.now()
println("Current Zoned DateTime: $currentZonedDateTime")
// Current Zoned DateTime: 2024-10-05T14:23:45.123+02:00[Europe/Paris]
```

### `Specifying a Different Time Zone`
```kotlin
import java.time.ZonedDateTime
import java.time.ZoneId

val zoneId = ZoneId.of("America/New_York")
val zonedDateTimeInNY = ZonedDateTime.now(zoneId)
println("ZonedDateTime in New York: $zonedDateTimeInNY")
// ZonedDateTime in New York: 2024-10-05T08:23:45.123-04:00[America/New_York]
```

### `Converting LocalDateTime to ZonedDateTime`
```kotlin
import java.time.LocalDateTime
import java.time.ZoneId
import java.time.ZonedDateTime

val localDateTime = LocalDateTime.now()
val zoneId = ZoneId.of("Asia/Tokyo")
val zonedDateTimeInTokyo = ZonedDateTime.of(localDateTime, zoneId)
println("ZonedDateTime in Tokyo: $zonedDateTimeInTokyo")
// ZonedDateTime in Tokyo: 2024-10-05T14:23:45.123+09:00[Asia/Tokyo]
```

### `Converting ZonedDateTime to Different Time Zones`
```kotlin
import java.time.ZonedDateTime
import java.time.ZoneId

val currentZonedDateTime = ZonedDateTime.now()

// Convert to Los Angeles time zone
val laZoneId = ZoneId.of("America/Los_Angeles")
val zonedDateTimeInLA = currentZonedDateTime.withZoneSameInstant(laZoneId)
println("ZonedDateTime in Los Angeles: $zonedDateTimeInLA")
// ZonedDateTime in Los Angeles: 2024-10-05T05:23:45.123-07:00[America/Los_Angeles]
```