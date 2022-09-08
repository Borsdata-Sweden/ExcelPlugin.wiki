# BD_STOCKPRICE_GLOBAL_DATE(Date; RemoveRange)
Return stockprice list of Nordic+Global instruments for one specific date.

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
Date|Get stockprice for date|yes|date|"2018-02-02"
RemoveRange|clear old data|no|string range|"A2:C100"

[RemoveRange](https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/RemoveRange)

## Sample
```
=BD_STOCKPRICE_GLOBAL_DATE("2019-01-02")
```

> Note. If you dont get any stockprice for a date then maybe this is a holliday or weekend?  
Also make sure you have " " around date.
