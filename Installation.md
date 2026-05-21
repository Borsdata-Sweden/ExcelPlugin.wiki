# Get Started 
Borsdata Excel Plugin is a file you need to manualy install into Excel.  
You need to know if you have excel version 32bit or 64bit. How to check this is shown below.  

[Installation Movie](https://youtu.be/Mt_mo4VXoFI)   
 
Follow this list with details in "Step by Step" below.

1. If you dont have an Api Key you need to apply for one in MyPage on Börsdata. Pro and Pro+.
  * Excel Plugin needs Pro membership.
  * REST API needs Pro+ membership.   

2. Download Zip file from github and unpack to local folder.     
   * Important to UNZIP to local folder. Using xll file inside the Zip file will not work!    
    * Dont Save the files in **OneDrive or Dropbox.** Please Save to a local folder.
 
3. Unblock the Security check in file Properties.   
4. Check if your Excel is installed as 32bit or 64bit.  
5. Install plugin in Excel. (See "Step by Step" below)    
    * Important! Add the folder where you have the .xll file to 'Trusted Locations' in Excel.  (See "Step by Step" below) 
6. Enter API Key in Borsdata Excel plugin  
7. Done




# Is my Excel 32bit or 64bit?

	1. Open Excel and go to File (1) -> Account (2).
	2. "About Excel" (3) -> Check if you have 32-bit or 64-bit (4). 


![Check bit version](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/CheckBitVersion1.png?)

> In Excel 2010 you go to "File"-> "Help" -> Check Version (32-bit or 64-bit)


# Add the .xll file folder to 'Trusted Locations' in Excel.
You need to tell Excel that the .xll folder is trusted before you install the .xll file.



1. Excel Options (Alternativ)
2. Securitycenter (Säkerhetscenter) -> `Settings for securitycenter`
3. Trusted Locations-> `Add new Location`
4. Browse.. -> Select the folder   
Done 


![Trust Location 1](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/excel-trusted1.png?)   
![Trust Location 2](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/excel-trusted2.png?)   
![Trust Location 3](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/excel-trusted3.png?)   

## Make sure that Add-ins => Require ApplicationsAdd-ins to be signed by Trusted Publisher is DISABLED.
- Make sure it's Not Checked.      
![Check addin disabled](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/trustdisable.png?)  


# Installation Step by step
Follow the steps to install the Borsdata Excel Plugin into Excel. 

1. Download zip file from github.   
![Download](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/githubzip.jpg?)   

> Chrome and Firefox can give a warning that file is not normaly used. Ignore this warning. Keep file.   
![ChromeWarning](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/ChromeWarning.jpg?)

2. When Zip file is downloaded you need to UnZip the Zip file into a new folder.  
Right-click on the Zip file and select "Extract All".   
[How to unzip](https://www.simplehow.tips/a/56/how-to-zip-and-unzip-files-in-windows10)  
Now you have a new folder with two .xll files that can be used by Excel.  



3. Important! Check that the file is not blocked.   
Right click on the file and select properties. Unblock the file.   
![blocked file](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/blocked.jpg)    


3. Important! Add the folder where you have the .xll file to 'Trusted Locations' in Excel. (See "Step by Step")

4. Open Excel and go to File.   
![Select File](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/File.png?)    
5. Option  
![Options](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/Options.png?)  
6. Add-Ins -> Go..   
![Addins Go](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/AddinsGo.png?)  
7. Browse...   
![Addin Browse](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/AddinBrowse.png?)  
8. Open the folder where you unzipped the Borsdata excel plugin. (See point 2)    
> Important! Dont save the .xll files in your OneDrive or Dropbox. Please Save files localy.    

![Select file](https://borsdata.blob.core.windows.net/images/ApiExcelPlugin/SelectFile.png?)    
There is two files in the folder. Select the file that match you Excel version.  
32bit => BorsdataExcelPlugin-packed  
64bit => BorsdataExcelPlugin64-packed  

9. Make sure Börsdata Excel is shown in Add-Ins avaible list.  
![addin ok](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/AddinOK.png?)  
Press Ok.  

10. Now you should see the Börsdata Ribbon in Excel.   
![Ribbon](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/Ribbon2.png?)  

11. Finally you need to enter your API KEY under SETTINGS.  
![ApiKey](https://bdresourcesprod.blob.core.windows.net/images/ApiExcelPlugin/settingsKey.png?)  

12. Now installation is ready!   

## Upgrade to new version of Excel Plugin
Download new zip from Github and replace your existing local .xll file.  
Restart Excel and you should have the new version automaticly loaded into excel.  

## How to Uninstall and Completely Remove an Excel Add-in
https://www.youtube.com/watch?v=5MVbR4pKAbU


## If Any problem
Please check the Error page.
https://github.com/Borsdata-Sweden/ExcelPlugin/wiki/Error-help

