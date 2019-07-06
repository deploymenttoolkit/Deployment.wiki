## ForAllUser functions
Functions ending with "ForAllUsers" are executed for each user.  
This means that for example a config file can be copied into each user directory. 
For this functions, paths have to be specified relative. The path is then converted into a user specific path.

### Examples
Copy a file from the files directory to each user:  
`($FileCopyForAllUsers($DT_FilesPath$\config.ini)$, 'Documents\ExampleApplication\config.ini') == '1')`

Create a registry key for all users:  
`('$RegCreateKeyForAllUsers(Win64, SOFTWARE\ExampleApplication, Config)$' == '1')`

## XML
Some functions can be added directly as an XML attribute. If a function can be used as an attribute can be seen in the example (documentation) of the function. If it contains an XML example, then it can be used inside XML.  
**Note: ** XML Attributes do not support inline variables!
### Example
```
<CustomActions>
	<Action ExectionOrder="BeforeDeployment">
		<FileCopy Source="C:\Windows\explorer.exe" Target="C:\Temp\explorer.exe" />
	</Action>
</CustomActions>
```

## Function list
* [File](FileFunctions)
* [Directory](DirectoryFunctions)
* [Registry](RegistryFunctions)