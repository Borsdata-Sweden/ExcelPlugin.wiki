# RemoveRange

> If you have DynamicArray you can skip RemoveRange

If Excel does not support Dynamic Array the old data is not automaticly deleted when function is changed.  
RemoveRange is a helper to clear data in RemoveRange before new data is added by formula.  
This makes sure that old data is correctly deleted.  

1. Remove range must be a Range inside a string. Like "C3:G100"
2. Don't add cell with Formula. Else Formula is deleted.

![RemoveRange](https://borsdata.se/images/ApiExcelPlugin/RemoveRange2.png)   
![RemoveRangex](https://borsdata.se/images/ApiExcelPlugin/RemoveRange1.png)  
The selected area will be deleted before new data is added.

[See Movie.](https://youtu.be/RhulKvgC7Hs)  
(Starts 2min into)