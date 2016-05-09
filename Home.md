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
`getUUID()`

`getUUID(Upper)`

##UIDFromDate

Sometimes we would need timestamp to used as unique IDs. In such case using UIDFromDate() function returns timestamp as String in the format "yyyyddMMHHmmssSS". This would return a String like - 2016050821031804 in 16 char length. This can be customized by adding a second parameter of value "yyddMMHHmmssSS". This would return 14 char unique identifier based on current timestamp like - 16050821031804.

Also we can specify the number of unique IDs we would need using the first parameter.

**Purpose**: To generate 14 or 16 Char Unique IDs based on Current time.

Minimum Parameter Required: 1
Maximum Parameter allowed: 2

**_Syntax_**: 

`UIDFromDate(No of UIDs expected,dateFromat)`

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

`UUIDFromDate(0,yyMMddHHmmssSS)`

## ListTag Functions

Often while automating Web services tests we would end up handling List tags that stores multiple values or items. RIT does not provides direct and straight forward methods to work with List in scripting. ListTag functions address this issue and provide functions to manipulate ListTags in scripting. There are 4 Custom Function included to work with List Tags
1. ListLookup
2. GetListItem
3. TagType
4. TagSize


listLookup(ListTag,item_to_lookup)
tagSize(TagName)
tagType(TagName)
getListItem(ListTag,index)


### ListLookup

_**Purpose:**_ To check if a list tag has a specific item. If an matching item is found, position of first match in the list tag is returned as an integer. If no match is found a value of -1 is received in the reply.

Minimum Parameter Required: 2
Maximum Parameter allowed: 2

**_Syntax_**

`listLookup(ListTag,item_to_lookup)`

* First parameter specifies the list tag on which lookup should be performed
* Second parameter specifies the value or item to be searched within the list tag.


**For example - **

Assume a list is setup to have the values as below - 

`tags["ListTag"]=['1','a','2','b','c']`

`listLookup(%%ListTag%%,b)`

The above function would return the index position of 'b' in ListTag as 3. Searching for a not existent value, say x. would return -1.


### GetListItem

_**Purpose:**_ To retrieve a value from specific index position in the ListTag

Minimum Parameter Required: 2
Maximum Parameter allowed: 2

**_Syntax_**

`getListItem(ListTag,index)`

* First parameter specifies the list tag from which a value is looked up and returned.
* Second parameter specifies the index position from where the value should be returned.

**For example - **

Assume a list is setup to have the values as below - 

`tags["ListTag"]=['1','a','2','b','c']`

`getListItem(%%ListTag%%,1)`

The above function call would return value from index position 1 in ListTag as 'a'. 

### TagType

_**Purpose:**_ During execution a Tag might happen to store either a single item or multiple items. It is decided during runtime. What happens if we try to access an item from index 1 of the Tag that actually has only 1 item for the specific test or iteration. It would cause runtime error. In order to avoid such situation it is best to check type of the Tag before we try to access it using index.

Minimum Parameter Required: 1
Maximum Parameter allowed: 1

**_Syntax_**

`tagType(ListTag)`

* The only parameter specifies the list tag for which a type is to be determined.

**For example - **

Assume a list is setup to have the values as below - 

`tags["ListTag"]=['1','a','2','b','c']`

`listType(%%ListTag%%)`

The above function call would return value of 2 for List Tags and if it has only one item listType would return a value of 1.

TagSize

_**Purpose:**_ Sometimes we would need to iterate specific test steps for each value or item in a list tag. In such cases we would need to calculate the size of the list tag. Using size() function in ECMAScript we could calculate size, but how to do it in legacy Function. TagSize function allows us to calculate and return the size of the ListTag in Legacy Function mode also.

Minimum Parameter Required: 1
Maximum Parameter allowed: 1

**_Syntax_**

`tagSize(ListTag)`

* The only parameter specifies the list tag for which size is to be determined.

**For example - **

Assume a list is setup to have the values as below - 

`tags["ListTag"]=['1','a','2','b','c']`

`listSize(%%ListTag%%)`

The above function call would return value of 5 for List Tags and if it has only one item listType would return a value of 1.
