### DirectoryExists
Parameters:
1. Path to the directory

Returns:
* 0: if the directory does not exist
* 1: if the directory exists

Example:  
`('$DirectoryExists(C:\temp)$' == '1')`
***
### DirectoryMove
Parameters:
1. Source directory
2. Target directory
3. [Optional] 0 (default) to not overwrite if directory exists, 1 to overwrite if directory exists
4. [Optional] 0 (default) to not move recursively, 1 to move recursively 

Returns:
* 0: Move failed
* 1: Move successful

Example:  
```
('$DirectoryMove(C:\temp, C:\temp2)$' == '1') 

<DirectoryMove Source="C:\temp" Target="C:\temp2" Overwrite="false" Recursive="false" />
```
***
### DirectoryCopy
Parameters:
1. Source directory
2. Target directory
3. [Optional] 0 (default) to not overwrite if directory exists, 1 to overwrite if directory exists
4. [Optional] 0 (default) to not move recursively, 1 to move recursively 

Returns:
* 0: Copy failed
* 1: Copy successful

Example:  
```
('$DirectoryCopy(C:\temp, C:\temp2)$' == '1') 

<DirectoryCopy Source="C:\temp" Target="C:\temp2" Overwrite="false" Recursive="false"/>
```
***
### DirectoryCopyForAllUsers
Parameters:
1. Source directory
2. Target directory
3. [Optional] 0 (default) to not overwrite if directory exists, 1 to overwrite if directory exists
4. [Optional] 0 (default) to not move recursively, 1 to move recursively 
5. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
6. [Optional] 0 (default) to not include the public profile, 1 to include the public profile

Returns:
* 0: Copy failed
* 1: Copy successful

Example:  
```
('$DirectoryCopyForAllUsers(C:\temp, Documents\temp)$' == '1') 

<DirectoryCopyForAllUsers Source="C:\temp\file.txt" Target="Documents\temp" Overwrite="false" Recursive="false" IncludeDefaultProfile="false" IncludePublicProfile="false" />
```
***
### DirectoryDelete
Parameters:
1. Path to the directory

Returns:
* 0: Delete failed
* 1: Delete successfully

Example:  
```
('$DirectoryDelete(C:\temp)$' == '1')

<DirectoryDelete Source="C:\temp" />
```
***
### DirectoryDeleteForAllUsers
Parameters:
1. Path to the directory
2. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
3. [Optional] 0 (default) to not include the public profile, 1 to include the public profile

Returns:
* 0: Delete failed
* 1: Delete successfully

Example:  
```
('$DirectoryDeleteForAllUsers(Documents\temp)$' == '1')

<DirectoryDeleteForAllUsers Source="Documents\temp" IncludeDefaultProfile="false" IncludePublicProfile="false"/>
```
***
### DirectoryCreate
Parameters:
1. Path to the directory

Returns:
* 0: Creation failed
* 1: Creation successfully

Example:  
```
('$DirectoryCreate(C:\temp)$' == '1')

<DirectoryCreate Source="C:\temp" />
```
***
### DirectoryCreateForAllUsers
Parameters:
1. Path to the directory
2. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
3. [Optional] 0 (default) to not include the public profile, 1 to include the public profile

Returns:
* 0: Creation failed
* 1: Creation successfully

Example:  
```
('$DirectoryCreateForAllUsers(Documents\temp)$' == '1')

<DirectoryCreateForAllUsers Source="Documents\temp" IncludeDefaultProfile="false" IncludePublicProfile="false"/>
```