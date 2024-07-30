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

## `Representations in output`

**Code**
```kotlin
        val oneDay : Duration = 1.days
        val oneHour : Duration = 1.hours
        val oneMinute : Duration = 1.minutes
        val oneSecond : Duration = 1.seconds
        val oneMilliSeconds : Duration = 1.milliseconds
        val oneMicroSeconds : Duration = 1.microseconds
        val oneNanoSeconds : Duration = 1.nanoseconds

        println("One Day:-------------------->  $oneDay")
        println("One hours:------------------>  $oneHour")
        println("One minutes:---------------->  $oneMinute")
        println("One Second:----------------->  $oneSecond")
        println("One Milli Seconds:---------->  $oneMilliSeconds")
        println("One Micro Seconds:---------->  $oneMicroSeconds")
        println("One Nano Seconds:----------->  $oneNanoSeconds")
```
**Output**
```kotlin
One Day:-------------------->  1d
One hours:------------------>  1h
One minutes:---------------->  1m
One Second:----------------->  1s
One Milli Seconds:---------->  1ms
One Micro Seconds:---------->  1us
One Nano Seconds:----------->  1ns
```

