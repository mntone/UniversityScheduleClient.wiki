## Field Guide
|Field      |Type                                                              |R/O     |Description|
|-----------|------------------------------------------------------------------|--------|-----------|
|id         |Integer                                                           |required||
|screen_name|String                                                            |required||
|message    |String                                                            |optional||
|names      |[Names](Object-Names)                                             |required||
|campuses   |[Campus](Object-Campus)[]                                         |optional||
|timetable  |KeyValuePair&lt;Integer (int), [PeriodInfo](Object-PeriodInfo)&gt;|required||