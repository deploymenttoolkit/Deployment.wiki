## Architecture
The toolkit supports both the 32 and 64 bit registry (WOW6432Node). Thats why the architecture has to be specified. If Win64 is specified on a 32 bit computer, it is automatically set back to Win32. To ensure that the registry key is always created "top-level" (and never in WOW6432Node) just always specify Win64 as architecture.

## Registry Hives
The following registry hives (format: [SHORTNAME] LONGNAME) are supported:
* [HKCR] HKEY_CLASSES_ROOT
* [HKCC] HKEY_CURRENT_CONFIG
* [HKCU] HKEY_CURRENT_USER
  * **Note:** This will be the user that runs the DeploymentToolkit, not the logged on user!
* [HKLM] HKEY_LOCAL_MACHINE
* [HKUS] HKEY_USERS

## Special profiles
Special profiles are for example service users or the well known SID of the administrators group.
These are excluded by default as they normally do not require user settings.

## Functions
### RegHasKey
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the sub key

Returns:
* 0: If the sub key does not exist
* 1: If the sub key exists

Example:  
`('$RegHasKey(Win64, HKEY_LOCAL_MACHINE\SOFTWARE, Test)$' == '1')`
***
### RegCreateKey
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the sub key to be created

Returns:
* 0: Failed to create the subkey
* 1: Subkey created successfully

Example:  
```
('$RegCreateKey(Win64, HKEY_LOCAL_MACHINE\SOFTWARE, Test)$' == '1')

<RegCreateKey Architecture="Win64" Path="HKEY_LOCAL_MACHINE\SOFTWARE" KeyName="Test" />
```
***
### RegCreateKeyForAllUsers
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the sub key to be created
4. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
5. [Optional] 0 (default) to not include special profiles, 1 to include special profile

Returns:
* 0: Failed to create the subkey
* 1: Subkey created successfully

Example:  
```
('$RegCreateKeyForAllUsers(Win64, SOFTWARE, Test)$' == '1')

<RegCreateKeyForAllUsers Architecture="Win64" Path="SOFTWARE" KeyName="Test" IncludeDefaultProfile="false" IncludeSpecialProfiles="false"/>
```
***
### RegDeleteKey
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the sub key to be deleted

Returns:
* 0: Failed to delete the subkey
* 1: Subkey deleted successfully

Example:  
```
('$RegDeleteKey(Win64, HKEY_LOCAL_MACHINE\SOFTWARE, Test)$' == '1')

<RegDeleteKey Architecture="Win64" Path="HKEY_LOCAL_MACHINE\SOFTWARE" KeyName="Test" />
```
***
### RegDeleteKeyForAllUsers
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the sub key to be deleted
4. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
5. [Optional] 0 (default) to not include special profiles, 1 to include special profile

Returns:
* 0: Failed to delete the subkey
* 1: Subkey deleted successfully

Example:  
```
('$RegDeleteKeyForAllUsers(Win64, SOFTWARE, Test)$' == '1')

<RegDeleteKeyForAllUsers Architecture="Win64" Path="SOFTWARE" KeyName="Test" IncludeDefaultProfile="false" IncludeSpecialProfiles="false"/>
```
***
### RegHasValue
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the value

Returns:
* 0: If the value does not exist
* 1: If the value exists

Example:  
`('$RegHasValue(Win64, HKEY_LOCAL_MACHINE\SOFTWARE\Test, TestValue)$' == '1')`
***
### RegSetValue
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the value to be created or set
4. The value
5. The value type (String, ExpandString, DWord, QWord)

Returns:
* 0: Failed to set the value
* 1: Value set successfully

Example:  
```
('$RegSetValue(Win64, HKEY_LOCAL_MACHINE\SOFTWARE\Test, TestValue, Test, String)$' == '1')

<RegSetValue Architecture="Win64" Path="HKEY_LOCAL_MACHINE\SOFTWARE\Test" ValueName="TestValue" Value="Test" Type="String"/>
```
***
### RegSetValueForAllUsers
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the value to be created or set
4. The value
5. The value type (String, ExpandString, DWord, QWord)
6. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
7. [Optional] 0 (default) to not include special profiles, 1 to include special profile

Returns:
* 0: Failed to set the value
* 1: Value set successfully

Example:  
```
('$RegSetValueForAllUsers(Win64, SOFTWARE\Test, TestValue, String)$' == '1')

<RegSetValueForAllUsers Architecture="Win64" Path="SOFTWARE\Test" ValueName="TestValue" Value="Test" Type="String" IncludeDefaultProfile="false" IncludeSpecialProfiles="false"/>
```
### RegGetValue
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the value

Returns:
* dynamic: The value

Example:  
`('$RegGetValue(Win64, HKEY_LOCAL_MACHINE\SOFTWARE\Test, TestValue)$' == 'Test')`
***
### RegDeleteValue
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the value to be deleted

Returns:
* 0: Failed to delete the value
* 1: Value deleted successfully

Example:  
```
('$RegDeleteValue(Win64, HKEY_LOCAL_MACHINE\SOFTWARE, Test)$' == '1')

<RegDeleteValue Architecture="Win64" Path="HKEY_LOCAL_MACHINE\SOFTWARE" ValueName="Test" />
```
***
### RegDeleteValueForAllUsers
Parameters:
1. Architecture (Win32/Win64)
2. Path to the key
3. The name of the value to be deleted
4. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
5. [Optional] 0 (default) to not include special profiles, 1 to include special profile

Returns:
* 0: Failed to delete the value
* 1: Value deleted successfully

Example:  
```
('$RegDeleteValueForAllUsers(Win64, SOFTWARE, Test)$' == '1')

<RegDeleteValueForAllUsers Architecture="Win64" Path="SOFTWARE\Test" ValueName="TestValue" IncludeDefaultProfile="false" IncludeSpecialProfiles="false"/>
```