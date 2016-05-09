Welcome to the RIT-OpenFramework wiki!

This page is let you familiarize with the Utilities / Custom Functions / Framework. Here we provide samples, screenshots and examples to explain the usage of Custom Functions.

## Excel Functions - 
There are three functions available within in the ExcelFunctions_<version.no>.jar
* WriteToExcel
* ReadFromExcel
* LookupExcelCol

For demonstration purpose we use the 

### WriteToExcel - 


_**Purpose:**_ To write a value to a cell in an excel workbook sheet. 
Minimum Parameter Required: 5
Maximum Parameter allowed: 5

**_Syntax_**

`writeToExcel(filepath,sheetname,rownum,colnum,value)`


* First parameter specifies the filename with path and file extension. 
* Second parameter specifies the Sheetname in the excel workbook.
* The cell to write is identified by the 3rd parameter (Row number) & 4rd parameter (Column Name).
* Value to be written is specified as the final parameter.

For example - 

`writeToExcel("%%PROJECT/ROOT_DIRECTORY%%/TestCases/ConvertTemp_TestCases_V1.00.xlsx",Valid,regex(add(%%TEST/ITERATION/NUMBER%%,1),"\\d+",1),L,PASSED)`


### ReamFromExcel

**Purpose:** To read content of a cell identified from the row number and column name provided as input.

Minimum Parameter Required: 4
Maximum Parameter allowed: 4

**Syntax**: 
readFromExcel(FilePath,SheetName,RowNum,ColName)

* First parameter specifies the filename with path and file extension. 
* Second parameter specifies the Sheetname in the excel workbook.
* The cell to write is identified by the 3rd parameter (Row number) & 4rd parameter (Column Name).

### LookupExcelCol

Purpose: To check if an excel column has a specific value. If it does have a value it would return the row number of the first match. If no match is found it would return a value of -1.

Minimum Parameter Required: 4
Maximum Parameter allowed: 4

**_Syntax_**: 
`readFromExcel(FilePath,SheetName,RowNum,ColName)`

* First parameter specifies the filename with path and file extension. 
* Second parameter specifies the Sheetname in the excel workbook.
* The cell to write is identified by the 3rd parameter (Row number) & 4rd parameter (Column Name).

_**Example**_:

`readFromExcel(%%PROJECT/ROOT_DIRECTORY%%/TestCases/ConvertTemp_TestCases_V1.00.xlsx,Valid,regex(add(%%TEST/ITERATION/NUMBER%%,1),"\\d+",1),L)`