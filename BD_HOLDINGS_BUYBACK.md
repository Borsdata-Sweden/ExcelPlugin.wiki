
## BD_HOLDINGS_BUYBACK(InstId; RemoveRange)

> Only Pro+ members    
> Only Nordic instruments

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
InstId|Instrument Id|yes|number|3
RemoveRange|clear old data|no|string range|"A2:C100"

Get list of Buyback for one Instrument.  (Only NORDIC)

[RemoveRange](https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/RemoveRange)



## Sample Nordic
```
=BD_HOLDINGS_BUYBACK(24)
```
Return Axfood buybacks.

