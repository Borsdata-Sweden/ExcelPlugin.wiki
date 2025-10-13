
## BD_INSTRUMENT_DESCRIPTION(InstId; Language; RemoveRange)

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
InstId|Instrument Id|yes|number|3
OverrideLang|Language|no|number|0 or 1
RemoveRange|clear old data|no|string range|"A2:C100"


[RemoveRange](https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/RemoveRange)


## Language
If null then function take language from settings. 
You can force language by passing 0=swedish, 1=english


## Sample Nordic
```
=BD_INSTRUMENT_DESCRIPTION(24)
```
Return Axfood description. Language from settings.

```
=BD_INSTRUMENT_DESCRIPTION(24;1)
```
Always return Axfood description in English.

### Sample Global (Pro+)
Same calls as Nordic
```
=BD_INSTRUMENT_DESCRIPTION(10214)
```
Return for Apple