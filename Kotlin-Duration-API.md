
| `Contents` |
| ---------- |
| [`Official Documentation`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#official-documentation) |
| [`Duration Units`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#duration-units) |
| [`Representations in Output`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#representations-in-output) |
| [`Representations in Whole Number`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#representations-in-whole-number) |
| [`Handling Negative, Positive Output and Checking Them`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#handling-negative-positive-output-and-checking-them) |
| [`Handling by Combining Different Duration Inputs`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#handling-by-combining-different-duration-inputs) |
| [`Measuring the Time Taken to Execute a Code Block`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#measuring-the-time-taken-to-execute-a-code-block) |
| [`Reversing the Input from Duration to String Input`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#reversing-the-input-from-duration-to-string-input) |
| [`Using ISO Formats: Conversion from Duration to ISO Format and Vice Versa`](https://github.com/devrath/Tardis-Alchemy/wiki/Kotlin-Duration-API#using-iso-formats-conversion-from-duration-to-iso-format-and-vice-versa) |



## `Official Documentation`
* [Documentation](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.time/-duration/)

## `Duration Units`
* NANOSECONDS
* MICROSECONDS
* MILLISECONDS
* SECONDS
* MINUTES
* HOURS
* DAYS

## `Representations in Output`

| Description     | Code                                           | Output |
|-----------------|------------------------------------------------|--------|
| One Day         | `val oneDay: Duration = 1.days`                | `1d`   |
| One Hour        | `val oneHour: Duration = 1.hours`              | `1h`   |
| One Minute      | `val oneMinute: Duration = 1.minutes`          | `1m`   |
| One Second      | `val oneSecond: Duration = 1.seconds`          | `1s`   |
| One Millisecond | `val oneMilliSeconds: Duration = 1.milliseconds`| `1ms`  |
| One Microsecond | `val oneMicroSeconds: Duration = 1.microseconds`| `1us`  |
| One Nanosecond  | `val oneNanoSeconds: Duration = 1.nanoseconds`  | `1ns`  |

## `Representations in Whole Number`

**code**
```kotlin
val oneDay: Duration = 1.days
val oneHour: Duration = 1.hours
val oneMinute: Duration = 1.minutes
val oneSecond: Duration = 1.seconds
val oneMilliSeconds: Duration = 1.milliseconds
val oneMicroSeconds: Duration = 1.microseconds
val oneNanoSeconds: Duration = 1.nanoseconds

println("One Day in whole no:-------------------->  ${oneDay.inWholeDays}")
println("One hours in whole no:------------------>  ${oneHour.inWholeHours}")
println("One minutes in whole no:---------------->  ${oneMinute.inWholeMinutes}")
println("One Second in whole no:----------------->  ${oneSecond.inWholeSeconds}")
println("One Milli Seconds in whole no:---------->  ${oneMilliSeconds.inWholeMilliseconds}")
println("One Micro Seconds in whole no:---------->  ${oneMicroSeconds.inWholeMicroseconds}")
println("One Nano Seconds in whole no:----------->  ${oneNanoSeconds.inWholeNanoseconds}")
```
**output**
```kotlin
One Day in whole no:-------------------->  1
One hours in whole no:------------------>  1
One minutes in whole no:---------------->  1
One Second in whole no:----------------->  1
One Milli Seconds in whole no:---------->  1
One Micro Seconds in whole no:---------->  1
One Nano Seconds in whole no:----------->  1
```

## `Handling Negative, Positive Output and Checking Them`

There are built-in extensions to check if a duration value is `positive` or `negative`.

**code**
```kotlin
val startDays: Duration = 9.days
val finalDays: Duration = 10.days
val result = startDays - finalDays
println("Are inputs positive:--> ${startDays.isPositive() && finalDays.isPositive()}")
println("Is result negative:--> ${result.isNegative()}")
```
**output**
```kotlin
Are inputs positive:--> true
Is result negative:--> true
```

## `Handling by Combining Different Duration Inputs`

**code**
```kotlin
val sixDays: Duration = 6.days
val twoHours: Duration = 2.hours
val fiftyFiveSeconds: Duration = 55.seconds

val result = sixDays + twoHours + fiftyFiveSeconds
println("Result:--> $result")
println("Result in Whole No:--> ${result.inWholeDays}")
```
**output**
```kotlin
Result:--> 6d 2h 0m 55s
Result in Whole No:--> 6
```

## `Measuring the Time Taken to Execute a Code Block`

**code**
```kotlin
val timeTaken = measureTime {
    // Some block of code --> Starting
    Thread.sleep(5000)
    // Some block of code --> Ending
}
println("Result:--> $timeTaken")
```
**output**
```kotlin
Result:--> 5.000973294s
```

## `Reversing the Input from Duration to String Input`

**code**
```kotlin
val input = "5d 3h 1s"
val parseToDuration = Duration.parseOrNull(input)
println("Result:--> ${parseToDuration?.inWholeDays}")
val inputTwo = "5d 1s 3s" // ---> Notice the order is important during parsing
val parseToDurationWithError = Duration.parseOrNull(inputTwo)
println("Result returns error:--> $parseToDurationWithError")
```
**output**
```kotlin
Result:--> 5
Result returns error:--> null
```

## `Using ISO Formats: Conversion from Duration to ISO Format and Vice Versa`
* This is useful when you want to send the duration to a server or store it in a database.
* We can convert into a number and do it, but the downside of this is someone who comes along later might misinterpret it and things can go wrong.
* We can use a standard way of using `ISO-8061`.

**code**
```kotlin
val sixDays: Duration = 6.days
val twoHours: Duration = 2.hours
val fiftyFiveSeconds: Duration = 55.seconds

println((sixDays + twoHours + fiftyFiveSeconds).toIsoString())
println(parseIsoStringOrNull("PT823H3M"))
```
**output**
```kotlin
PT146H0M55S
34d 7h 3m
```