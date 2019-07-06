Custom actions can be used to extend the deployment with several functionalities.  
For example, custom actions can be used to copy a config file after a software has been installed.  

Custom actions can be used both on install and uninstall. To use custom actions add the specific attribute to the install or uninstall XML:
```
<CustomActions>
	<Action ExectionOrder="BeforeDeployment">
	</Action>
	<Action ExectionOrder="AfterDeployment">
	</Action>
</CustomActions>
```
There is no limit on how many 'Actions' can be added. Beware that each action adds time to the deployment.
There is also no limit on how many 'Jobs' can be added per action. Beware that each job adds time to the deployment.

### Example
```
<CustomActions>
	<Action ExectionOrder="BeforeDeployment">
		<FileCopy Source="C:\Windows\explorer.exe" Target="C:\Temp\explorer.exe" />
		<FileCopy Source="C:\Windows\explorer.exe" Target="C:\Temp\explorer2.exe" />
	</Action>
</CustomActions>
```

## ExecutionOrder
Actions can be executed either before or after the deployment.  
If nothing is specified then 'BeforeDeployment' is assumed.  
**Note:** AfterDeployment actions are only executed if the deployment was a success.

## Conditions
Each Action can have a condition. The condition is evaluated before the Jobs inside the action are executed.  
Jobs are only executed if the condition evaluated to be true.  
See [Scripting](Scripting) for more information on how to create conditions.  
### Example
The following action is only executed if the directory "C:\Temp" exists.
```
<CustomActions>
	<Action Condition="('$DirectoryExists(C:\Temp)$' == '1')">
		<FileCopy Source="C:\Windows\explorer.exe" Target="C:\Temp\explorer.exe" />
		<FileCopy Source="C:\Windows\explorer.exe" Target="C:\Temp\explorer2.exe" />
	</Action>
</CustomActions>
```