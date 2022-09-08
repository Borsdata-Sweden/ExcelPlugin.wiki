## BD_STOCKPRICE_LAST(RemoveRange)
Return stockprice list of the last added price for Nordic instruments.

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
RemoveRange|clear old data|no|string range|"A2:C100"

[RemoveRange](https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/RemoveRange)

## Samples
```
=BD_STOCKPRICE_LAST()
```

> Note. As we only provide EndDay Stockprice this is normaly the previous day.  
We update new stockprices when Market closes.

