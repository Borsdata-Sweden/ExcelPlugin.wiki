## FUNCTIONS

[`BD_INSTRUMENTS()`](#bd_instruments)   
[`BD_STOCKPRICE(InstId; StartDate; EndDate)`](#bd_stockpriceinsid-startdate-enddate)   
`BD_STOCKPRICE(InstId; StartDate; EndDate)`  
`BD_SCREENER_KPI(KpiId; CalcGroup; Calc; Standing)`   
`BD_HISTORY_KPI(InstId; KpiId; ReportType; PriceType; Standing)`  
`BD_KPI_SUMMARY(InstId; ReportType; Fixed)`  
`BD_REPORT_YEAR(InstId; Standing; Fixed)`  
`BD_REPORT_R12(InstId; Standing; Fixed)`  
`BD_REPORT_QUARTER(InstId; Standing; Fixed)`  


## BD_INSTRUMENTS()
Get list with all Instruments

### Sample
```
=BD_INSTRUMENTS()
```
## BD_STOCKPRICE(InsId; StartDate; EndDate)  

Get all Stockprice history for one instrument.    
You can add a time range.  

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
InsId|Instrument ID|yes|number|97
StartDate|Oldest date from now|no|String|"2018-01-01"
EndDate|Closest date  from now|no|String|"2018-02-01"


## Samples
```
=BD_STOCKPRICE(97)  
```
Get all stockprice history of Stock Hennes & Mauritz B  
```
=BD_STOCKPRICE(97;"2018-01-01";"2018-02-01")
```
Get  stockprice history for a dateperiod  
```
=BD_STOCKPRICE(B1;A1;A2)
```
Cell reference.
B1 is the number of instrument. 
A1 and A2 is date. 
``# ``
```
=BD_STOCKPRICE(B1;A1;IDAG())
```
To get last date you can user formula  =TODAY()  or  =IDAG()
