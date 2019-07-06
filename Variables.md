## Variables as function parameters
Variables can be used as a parameter for a function. Example:   
`('$DirectoryExists($windir$)$' == '1')`

## EnvironmentVariables
All EnvironmentVariables of Windows are automatically added as a variable.  
For example: `%windir%` -> `$windir$`  
**Note:** Environmentvariables containing a '(' or ')' are replaced with a '[' or ']'.  
For example: `%programfiles(x86)%` -> `$programfiles[x86]$`

## Variable list

### Is64Bit
Returns '1' if the operating system is a 64 bit operating system  
`($Is64Bit$' == '1')`

### Is64BitProcess
Returns '1' if the current process is a 64 bit process  
`('$Is64BitProcess$' == '1')`

### Is32Bit
Returns '1' if the operating system is a 32 bit operating system  
`('$Is32Bit$' == '1')`

### Is32BitProcess
Returns '1' if the current process is a 32 bit process  
`('$Is32BitProcess$' == '1')`

### DT_InstallPath
Returns the install path of the DeploymentToolkit  
`('$DT_InstallPath$' != '')`

### DT_FilesPath
Returns the files folder path of the current Deployment  
`('$DT_FilesPath$' != '')`

### DT_DeploymentUniqueName
Returns a unique name for this deployment  
`('$DT_DeploymentUniqueName$' != '')`

### DT_IsTaskSequence
Returns '1' if the DeploymentToolkit is running inside an SCCM task sequence  
`('$DT_IsTaskSequence$' == '1')`

### LogonUser
Returns the name of the currently logged on user  
`('$LogonUser$' == 'user_xyz')`

### LogonDomain
Returns the domain of the currently logged on user  
`('$LogonDomain$' == 'domain_xyz')`

### WindowsBuild
Returns the WindowsBuild of the machine the DeploymentToolkit is running on.  
See <https://docs.microsoft.com/en-us/windows/win32/msi/operating-system-property-values>    
`('$WindowsBuild$' >= '9200')`

### ComputerName
Returns the computer name  
`('$ComputerName$' == 'computer_xyz')`

### Date
Returns the current date  

### Time
Returns the current time  
