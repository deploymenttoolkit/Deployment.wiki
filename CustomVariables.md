CustomVariables can be used to add custom variables to the scripting engine.
CustomVariables can be added inside the settings.xml:
```
<CustomVariables>
	<CustomVariable Name="IsWindowsInstalled" Script="function IsWindowsInstalled { return Test-Path C:\Windows }" />
</CustomVariables>
```

CustomVariables use PowerShell for evaluation. You cannot overwrite already existing variables.
The name should only contain letters. The name should never contain '(' or ')'.
These characters are replaced by '[' or ']', if used.  
**Note:** CustomVariables are spawned in a separate PowerShell engine. Therefore they add overhead (= extra time) to the deployment. Only use these if necessary. Build-in variables are faster!  
**Note:** Each CustomVariable is spawned in a separate PowerShell engine. By default its not possible to share variables between 2 custom variables. You can use the 'Environment' attribute to share a engine between 2 custom variables:
```
<CustomVariable Name="IsEnvironment" Script="$environment = &apos;TEST&apos;; function IsEnvironment { return &apos;Test&apos; }" Environment="Test"/>
<CustomVariable Name="IsEnvironmentTest" Script="function IsEnvironmentTest { return $environment }" Environment="Test"/>
```
**Note:** PowerShell scripts have to be XML encoded. Use an online encoder like [FreeFormater](https://www.freeformatter.com/xml-escape.html) to escape the script properly before adding it into the XML.  
Otherwise the deployment may fail!