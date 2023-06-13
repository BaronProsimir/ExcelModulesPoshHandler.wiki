## SYNOPSIS ##
Exports the Excel VBAProject members from the passed Excel file/s into the folders.

## DESCRIPTION ##
Exports the Excel VBAProject members from the passed Excel file/s into the folders.

## LINK ##
Function documentation: https://github.com/BaronProsimir/ExcelModulesPoshHandler/wiki/Export_ExcelModulesAll  

Contact the author: BaronProsimir@gmail.com  
Project repository: https://github.com/BaronProsimir/ExcelModulesPoshHandler/

## EXAMPLES ##

#### Example 1 ( Default use of the Export-ExcelMacrosAll function ) ####

```PowerShell
# Exports content of the VBAProject from the 'TestFile.xlsm' into the current directory hierarchized into folders:
Export-ExcelMacrosAll -Path "$env:USERPROFILE\Documents\ExcelFile\TestFile.xlsm";
```

*NOTE> Root folder of the hierarchy will be named 'TestFile.xlsm_VBAProject' - default.*

#### Example 2 ####

```PowerShell
# Exports content of the VBAProject from the 'TestFile.xlsm' into the 'Macros' folder hierarchized into folders:
Export-ExcelMacrosAll -Path "$env:USERPROFILE\Documents\ExcelFile\TestFile.xlsm" -Destination "$env:USERPROFILE\Documents\Macros";
```

*NOTE> Root folder of the hierarchy will be named 'TestFile.xlsm_VBAProject' - default.*

#### Example 3 ####

```PowerShell
# Exports all VBA modules from the 'TestFile.xlsm' into the 'Macros' folder hierarchized into folders:
Export-ExcelMacrosAll -Path "$env:USERPROFILE\Documents\ExcelFile\TestFile.xlsm" -Destination "$env:USERPROFILE\Documents\Macros" -ExportFolderName "TestFileVbaModules";
```

*NOTE> Root folder of the hierarchy will be named "TestFileVbaModules".*

## INPUTS ##
System.String[]

## OUTPUTS ##
System.IO.File