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


### ReadFromExcel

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
`lookupExcelCol(filepath,sheetname,colname,valueToCheck)`

* First parameter specifies the filename with path and file extension. 
* Second parameter specifies the Sheetname in the excel workbook.
* Third parameter specifies the column name to be searched.
* Fourth parameter specifies the value to search in the column name.

_**Example**_:

`lookupExcelCol(%%PROJECT/ROOT_DIRECTORY%%/TestCases/ConvertTemp_TestCases_V1.00.xlsx,Valid,L,FAILED)`

##TextFromFile

There is a built in function included with Full RIT version to read contents from text files. However this function is missing from Starter Edition. This restricts the ability to build and use JavaScript library in Starter Edition. So I created an alternate version to support the same functionality.

**Purpose**: To read contents of a text file. File is mentioned as the parameter to the function call with full path, name and extension.

Minimum Parameter Required: 1
Maximum Parameter allowed: 1

**_Syntax_**: 
`hgtextFromFile(FilePath)`

**Example**

hgtextFromFile("%%PROJECT/ROOT_DIRECTORY%%/Notes/Sample.txt")

##GetUUID

On most situations and testing needs we would need to create and use Unique IDs. Like trace IDs in stubs or message IDs for JMS / MQ messages.

**Purpose**: To generate UUIDs.

Minimum Parameter Required: 0
Maximum Parameter allowed: 1

* There is only one parameter which is optional. Sending a value of 'UPPER' or 'upper' would return the UUIDs in Uppercase.

**_Syntax_**: 
'getUUID()'

'getUUID(Upper)'

##UIDFromDate

Sometimes we would need timestamp to used as unique IDs. In such case using UIDFromDate() function returns timestamp as String in the format "yyyyddMMHHmmssSS". This would return a String like - 2016050821031804 in 16 char length. This can be customized by adding a second parameter of value "yyddMMHHmmssSS". This would return 14 char unique identifier based on current timestamp like - 16050821031804.

Also we can specify the number of unique IDs we would need using the first parameter.

**Purpose**: To generate 14 or 16 Char Unique IDs based on Current time.

Minimum Parameter Required: 1
Maximum Parameter allowed: 2

**_Syntax_**: 

'UIDFromDate(No of UIDs expected,dateFromat)'

* First parameter specifies number of Unique IDs to be returned. If only one ID to be returned just pass 0 for the first parameter.
* Second parameter is optional and specifies the date format to be used to create the unique IDs.
Acceptable formats are - 
yyyyMMddHHmmssSS
MMddyyyyHHmmssSS
ddMMyyyyHHmmssSS
yyMMddHHmmssSS
MMddyyHHmmssSS
ddMMyyHHmmssSS

Note: If second parameter is not passed in the function call, default date format would be yyyyMMddHHmmssSS.

**Example**

'UUIDFromDate(0,yyMMddHHmmssSS)'