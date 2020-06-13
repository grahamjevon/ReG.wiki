## # **Configuration file**

You can configure some values to make the program work for your particular needs. The following settings can be changed

**Hierarchy**

You must list the levels within your institutions hierarchy inside square brackets. Each level should be entered inside inverted commas and each level should be separated by a comma. You should list the hierarchy levels in order. The highest level at the start and the lowest level at the end. For example:

["Collection", "Series", "File", "Item"]

When you run the program, if the hierarchy column contains any data not found in the configured hierarchy list, you will be warned and given three options to proceed.

If the configuration file is not present or the setting is blank, the program will default to the following hierarchy:
["Fonds","Sub-fonds","Sub-sub-fonds","Sub-sub-sub-fonds","Series","Sub-series","Sub-sub-series","Sub-sub-sub-series","File","Item","Sub-item","Sub-sub-item","Sub-sub-sub-item"]

**Encoding**

The default encoding is utf-8-sig. In most instances, you should leave this unchanged.

**ImportFilepath**

This will tell the program where to find the file you want to import. For example, if your file is located in the desktop, you should enter the following path: "C:/Desktop"

If the configuration file is not present or the setting is blank, the program default to looking for the file in the same folder that the ReG software is located.

**ImportPathUsePrefix**

This requires a "Yes" or "No" answer.

Selecting "Yes" will impact the import file path. It will use the prefix to find a folder within the specified file path that contains that prefix before it looks for the file to import.

**ExcelWorksheet**

If you import an Excel file that contains multiple worksheets, you must inform the program which worksheet you want to import.

This configuration setting gives you the opportunity to specify the name of the particular worksheet you want to import. This is useful if you will regularly use the program on the same worksheet name. When you run the program it will automatically import the specified worksheet. If specified worksheet name is not present, you will be asked to select the name of the worksheet you wish to import.

If the worksheet name is likely to change, you can leave this setting blank. When you run the program on a spreadsheet with more than one worksheet, you will be asked which worksheet you want to import.

**HierarchyColumnName**

You should enter the name of the column that contains your hierarchy data. The program will read this column in order to generate the references.

When you run the program, if this column name is not present in the imported dataset, you will be asked to select a column within that dataset.

If the configuration file is not present or the setting is blank, the program use the default column name "Level".

**RefGenColumnName**

You should enter the name of the column where you want the reference numbers to be generated.

_When you run the program:_
* If this column name is not present in the imported dataset, this column will be added to the dataset.
* If this column is present, the data in this column will be overwritten. If this column contains any data, you will be warned before it overwrites any data.

If the configuration file is not present or the setting is blank, the program use the default column name "Reference".

**OutputFormat**

You can choose to export the tranformed data set in one of three formats:
1. "csv"
2. "xls"
3. "xlsx"

If the configuration file is not present or the setting is blank, the program will default to csv.

**ImportFilepath**

This will tell the program where to export the file(s) it generates. For example, if you want to export the file to your desktop, you should enter the following path: "C:/Desktop"

If the configuration file is not present or the setting is blank, the program default to exporting the file to the same folder that the ReG software is located.

**ImportPathUsePrefix**

This requires a "Yes" or "No" answer.

Selecting "Yes" will impact the export file path. It will use the prefix to find a folder that within the specified filepath that contains that prefix before it exports the file.


# Single Child Records

If your dataset contains any single child records (e.g. A "Series" that contains only one "File"), the program will warn you. It will:
* Tell you how many single child records have been found per level
* Tell you the row numbers where these can be found in the original dataset (to help you manually validate the records)
* Export a subset of data containing containing just the single child records and their parents (to help you manually validate the records).