# Installation guide - from PowerShell Gallery #

**The `ExcelModulesPoshHandler` module is currently <ins>not</ins> the [PowerShell gallery.](https://www.powershellgallery.com "Powershell Gallery | Home")**

# Installation guide - from ZIP #

  1. [Download](https://github.com/BaronProsimir/ExcelModulesPoshHandler/archive/refs/heads/master.zip) the `ExcelModulesPoshHandler` module.
  2. Extract the downloaded folder:

  ```PowerShell
    Expand-Archive -Path "$env:USERPROFILE\Downloads\ExcelModulesPoshHandler-master.zip" -DestinationPath "$( ($env:PSModulePath -split ';')[0] )";
  ```

  *More info about the `Expand-Archive` command you can find [here.](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.archive/expand-archive?view=powershell-5.1 "Expand-Archive reference")*

  3. Add the following line to your [$PROFILE](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-5.1#the-profile-variable "about Profiles - The $PROFILE variable") file:

  ```PowerShell
    Import-Module -Name "$( ($env:PSModulePath -split ';')[0] )\ExcelModulesPoshHandler-master\ExcelModulesPoshHandler.psd1";
  ```

  4. **🎉🎉 DONE. Your are ready to use the module. 🎉🎉** 