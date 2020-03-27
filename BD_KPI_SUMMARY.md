## BD_KPI_SUMMARY(InstId; ReportType; Fixed)
Return table of reportdata and Kpis.   
Same data as you get from Borsdata Excel Export.  

Syntax|Description|Required|Type|Sample
-----|-----|-----|-----|-----
InstId|Instrument Id|yes|number|3
ReportType| asd  |yes|string|0, 1
Fixed|Return Fixed number of history data.|no|number|1 to 100

### Sample
```
=BD_KPI_SUMMARY(3;"year")
```
Return table for ABB based on Year reports
```
=BD_KPI_SUMMARY(3;"r12";5)
```
Return table of last five, R12 reports for ABB. 

