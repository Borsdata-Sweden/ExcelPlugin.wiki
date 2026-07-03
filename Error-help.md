# Error page

Here is some common errors we found using the Excel Plugin.  
Please check [Latest Logfile](https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/Excel-Buttons) (link in Settingsmenu) to find more details about error.   


## OneDrive and Dropbox folders - Plugin Stops working or Excel Crashes
Some users report that plugin stops working in OneDrive and Dropbox folder.  
Also that Excel Crashes when calling functions.   

Please move .xll files to a local folder outside OneDrive or Dropbox. 
You need to restart excel and install plugin again.  


## Microsoft security changes (Sinces March 2023)  
MS now always block all xll files to prevent malwares.       
You need to open the file property and unblock after download new versions.      
https://support.microsoft.com/sv-se/topic/excel-blockerar-inte-betrodda-xll-till%C3%A4gg-som-standard-1e3752e2-1177-4444-a807-7b700266a6fb   
![blocked file](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/blocked.jpg)  



## Excel Plugin installation error
* Error message on startup excel, that file is corrupt.  
This can happen if you select the .xll file directly inside the Zip file.  
The .xll inside the Zip file is a compressed file and will not work.   
You need to UnZip to a new folder and then select the .xll file.  

* Did you pick the correct .xll version? Is your Excel 32bit or 64bit? (Not always same as windows version)  
https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/Installation#is-my-excel-32bit-or-64bit

* Try install the latest .Net version. Excel Plugin need .Net to work.          
https://dotnet.microsoft.com/download/dotnet-framework 


* Double check filepath to .xll file.
Do you have correct file selected in excel?   
![filepath](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/filepath.png)

## Plugin give Error when press Settings?

<img width="1252" height="318" alt="image" src="https://github.com/user-attachments/assets/a2cfd067-b9b4-40cf-bf35-9a4e4fe26f9c" />  

Make sure that Add-ins => Require ApplicationsAdd-ins to be signed by Trusted Publisher is DISABLED.  
https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/Installation#make-sure-that-add-ins--require-applicationsadd-ins-to-be-signed-by-trusted-publisher-is-disabled


## Excel Plugin worked and then stopped working?
Excel have some security issues with .xll files.   
Excel can unload or block .xll files if excel decide its not safe.  

> After each point restart Excel to check if .xll file loads ok.  
> Important to restart excel. 
 
* Add the .xll file folder to 'Trusted Locations' in Excel. (See below)

* Check that Plugin has not been disabled.    
Go to Add-Ins list and check that "Börsdata Excel" is checked.  
https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/Installation#installation-step-by-step  
(Step 7)  

* Check if File OR Folder is Locked or Write protected.   
Right click on .xll file and select 'properties'.    
If its Locked - then Excel can not load .xll file.    
![Locked](https://borsdata.blob.core.windows.net/images/ApiExcelPlugin/excelplugin-safe.jpg)


* Try reinstall Excel Plugin to a new folder on your computer.   

* Try add Excelplugin to a folder Outside **Dropbox** or **OneDrive**.  
This folders is synced and changed automaticly. This can cause problems. 



## Add the .xll file folder to 'Trusted Locations' in Excel.
Excel have some security issues with .xll files.     
This tells excel that the .xll folder is safe to use.  

1. Excel Options (Alternativ)
2. Securitycenter (Säkerhetscenter) -> `Settings for securitycenter`
3. Trusted Locations-> `Add new Location`
4. Browse.. -> Select the folder where you have the .xll files  
5. **Done**
6. Now Try reinstall .xll file with Add-ons menu.

![Trust Location 1](https://borsdata.blob.core.windows.net/images/ApiExcelPlugin/excel-trusted1.png)
![Trust Location 2](https://borsdata.blob.core.windows.net/images/ApiExcelPlugin/excel-trusted2.png)
![Trust Location 3](https://borsdata.blob.core.windows.net/images/ApiExcelPlugin/excel-trusted3.png)







## Excel shows error in Formula   
* Please check latest Logfile (link in Settingsmenu) to find more details about error.    
* Is API KEY valid? Double check APIKEY on Borsdata MyPage.  

* Can you call API? Maybe antivirus, firewall is blocking API call?
Try past this into you webbrowser.   
https://apiservice.borsdata.se/v1/instruments?authKey=APIKEY   
Replace [APIKEY] with your key.    
If you get back alot of json data {"instruments":[{"insId":2,"name":"AAK", }... then API Call is OK.   
If not then you need to find what is blocking.  


## Excel frezze/hangs when loading API data. 
This may be caused by a circular reference.  
Two cells is updating and trigger API calls to loop forever.  
https://www.ablebits.com/office-addins-blog/2015/12/15/circular-reference-excel/  

Try check logfile and see if you find alot if API calls that is the same.  
Probably there is hundreds of same calls if you have a circular reference. 
This repeted function is a circular reference and you need to fix this.  

## Now() hangs Excel?
=Now() is a versile excel function that always trigger new calulation because of the time changes.  
Use =Today() function instead to only get Date (without time).

NEVER use =NOW() inside the =BD_ function.  Always reference from ouside cell.  

Not working = BD_STOCKPRICE(97;NOW()-10;NOW())   
Working = BD_STOCKPRICE(97;B1;B2)   
Move =NOW() formula to B1 and B2        
 

## ERROR - Add-ins have been disabled Or Real-time data servers have been disabled

- Check Trusted Location

- Make sure that Add-ins => Require ApplicationsAdd-ins to be signed by Trusted Publisher is DISABLED.   
Make sure it's Not Checked.      
![Check addin disabled](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/trustdisable.png)  


## How to Uninstall and Completely Remove an Excel Add-in
https://www.youtube.com/watch?v=5MVbR4pKAbU

## If you getting Warning everytime you start Excel that plugin is missing. 

> Warning Advanced!

1. Open *Regedit*

2. Go to latest version of Excel in Registry
- Dator\HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\(LASTEST VERSION)\Excel\Options     
- Dator\HKEY_CURRENT_USER\SOFTWARE\Microsoft\Office\(LASTEST VERSION)\Excel\Add-in Manager      

3. Check if there is any Data that points to Borsdata plugin path.
If there is data then delete this value. (Right click -> delete)

4. Restart Excel

