# General

In the past I used only one '.psm1' source, but this is hard when the source is long. Breaking up a module in separate sources a dot source is possible, but processing this makes it a little slower.

## Use a manifest

For me this is a good solution, but you need skip the `RootModule`. You can also use `FunctionsToExport = '*'` if you always export all functions.

##### Example

```
@{

# Script module or binary module file associated with this manifest.
# RootModule = 'CHiTools.psm1'

...

# Modules to import as nested modules of the module specified in RootModule/ModuleToProcess
NestedModules = @('CHiTools.psm1'
                  'Convert-ObjectToList.ps1'
                  'Get-ShortString.ps1'
                  'Get-TypeName.ps1'
                  'Get-WeekOfYear.ps1'
                  'Send-ObjectAsHTMLTableMessage.ps1'
                  'Test-IsElevated.ps1'
                  'Write-Speech.ps1'
                 )

# Functions to export from this module, for best performance, do not use wildcards and do not delete the entry, use an empty array if there are no functions to export.
FunctionsToExport = @('Convert-ObjectToList'
                      'Get-ShortString'
                      'Get-TypeName'
                      'Get-WeekOfYear'
                      'Send-ObjectAsHTMLTableMessage'
                      'Test-IsElevated'
                      'Write-Speech'
                     )

...

}
```