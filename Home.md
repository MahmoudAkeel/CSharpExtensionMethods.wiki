# Introduction

***

# C# Extension Methods for daily programming usage.

***
## Dictionary Extensions
> ### TryGetValueOrDefault

* _Dictionary extension method that searches for a given key_ 
* _if the key exists it will return the value_
* _otherwise it will return a default value by supplying a pre-defined default value as `Func<Result>`_

**_example_**

```
 Dictionary<int, List<string>> x = new Dictionary<int, List<string>>
            {
                { 1, new List<string>() { "A", "B" } },
                { 2, new List<string>() { "D", "E" } },
                { 3, new List<string>() { "F", "G" } }
            };
            // Key exist so it will return the value 
            var key1Values =  x.TryGetValueOrDefault(1 , () => new List<string>()); // >> {"A" , "B"}

            // Key is not exist, so instead of returning default value [NULL], it will return new override return valuw
            var key9Values = x.TryGetValueOrDefault(9, () => new List<string>()); // >> {} empty list not null
```


## Boolean Extensions

> ### IsTrue
`result.IsTrue() ? InCaseOfTrue() : InCaseOfFalse();`

> ### IsFalse
```  
if (result.IsFalse())
   {
     //....
   }
```

## DateTime Extensions

> ### ToLastDayTime 
_return new DateTime instance with the same date and (23:59:59) time. So it will replace the time to end day time_
_example
```
var dateTime = DateTime.Now; // 26.08.2021 19:00:00
var dateWithEndDayTime = dateTime.ToLastDayTime(); // 26.08.2021 23.59.59
```

> ### ToStartDayTime
_return new DateTime instance with the same date and (00:00:0) time. So it will trim the time part_
_example
```
var dateTime = DateTime.Now; // 26.08.2021 19:00:00
var dateWithEndDayTime = dateTime.ToStartDayTime(); // 26.08.2021 00.00.00
```
> ### ToArabicDayName
_return Arabic string name according to the date (السبت, الأحد, الاثنين, الثلاثاء, الأربعاء, الخميس, الجمعة)

_example
`var arabicDayName =  DateTime.Now.ToArabicDayName(); // 26.08.2021 الخميس`


## Enum Extensions

> ### ToNumber
_Get the equivalent number for the enum
```
var defaultWay =  (int) ErrorCodeEnum.NoSettingKeyFound; //  using CAST
var newWay =  ErrorCodeEnum.NoSettingKeyFound.ToNumber(); // using extension method 
```

> ### ToNumberString
_Get the equivalent number for the enum as string, not as a number
```
var defaultWay =  ((int)ErrorCodeEnum.NoSettingKeyFound).ToString(); //  using CAST then ToString()
var newWay =  ErrorCodeEnum.NoSettingKeyFound.ToNumberString(); // using extension method 
```

## Object Extensions

> ### IsNotNull
_Validate if the object instance is not null 
```
 public void TestMethod(string value)
        {
            if (value.IsNotNull())
            {
                // ......
            }
        }
```

## Collection Extensions

> ### AnyGuard
_working as original **` Any()`** but safe against `Null exception`
```
 public void TestMethod(List<string> values)
        {
            if (values.AnyGuard())
            {
                // ......
            }
        }
```

> ### EmptyOrNull
_check if ICollection instance is empty or null
```
 public void TestMethod(List<string> values)
        {
            if (values.EmptyOrNull())
            {
                // ......
            }
        }
```



