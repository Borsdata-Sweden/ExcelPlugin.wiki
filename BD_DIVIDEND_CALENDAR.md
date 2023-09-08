## BD_DIVIDEND_CALENDAR(InstId; RemoveRange)

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
InstId|Instrument Id|yes|number|24
RemoveRange|clear old data|no|string range|"A2:C100"

[RemoveRange](https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/RemoveRange)


## Sample Nordic
```
=BD_DIVIDEND_CALENDAR(24)
```
Return list of Axfood dividend dates and type.


### Sample Global (Pro+)
Same calls as Nordic
```
=BD_DIVIDEND_CALENDAR(10214)
```
Return list of Apple dividend dates and type.