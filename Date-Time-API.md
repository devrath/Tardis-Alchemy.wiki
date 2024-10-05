<div align="center">

| `Contents` |
| ---------- |
| [`LocalDate`](https://github.com/devrath/Tardis-Alchemy/wiki/Date-Time-API#localdate) |
| [`LocalTime`](https://github.com/devrath/Tardis-Alchemy/wiki/Date-Time-API#localdate) |

</div>

# `LocalDate`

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