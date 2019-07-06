### FileExists
Parameters:
1. Path to the file

Returns:
* 0: if the file does not exist
* 1: if the file exists

Example:  
`('$FileExists(C:\temp\file.txt)$' == '1')`
***
### FileMove
Parameters:
1. Source file
2. Target file
3. [Optional] 0 (default) to not overwrite if file exists, 1 to overwrite if file exists

Returns:
* 0: Move failed
* 1: Move successful

Example:  
```
('$FileMove(C:\temp\file.txt, C:\temp\file2.txt)$' == '1') 

<FileMove Source="C:\temp\file.txt" Target="C:\temp\file2.txt" Overwrite="false" />
```
***
### FileCopy
Parameters:
1. Source file
2. Target file
3. [Optional] 0 (default) to not overwrite if file exists, 1 to overwrite if file exists

Returns:
* 0: Copy failed
* 1: Copy successful

Example:  
```
('$FileCopy(C:\temp\file.txt, C:\temp\file2.txt)$' == '1') 

<FileCopy Source="C:\temp\file.txt" Target="C:\temp\file2.txt" Overwrite="false" />
```
***
### FileCopyForAllUsers
Parameters:
1. Source file
2. Target file
3. [Optional] 0 (default) to not overwrite if file exists, 1 to overwrite if file exists
4. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
5. [Optional] 0 (default) to not include the public profile, 1 to include the public profile

Returns:
* 0: Copy failed
* 1: Copy successful

Example:  
```
('$FileCopyForAllUsers(C:\temp\file.txt, Documents\file2.txt)$' == '1') 

<FileCopyForAllUsers Source="C:\temp\file.txt" Target="Documents\file.txt" Overwrite="false" IncludeDefaultProfile="false" IncludePublicProfile="false" />
```
***
### FileDelete
Parameters:
1. Path to the file

Returns:
* 0: Delete failed
* 1: Delete successfully

Example:  
```
('$FileDelete(C:\temp\file.txt)$' == '1')

<FileDelete Target="C:\temp\file.txt" />
```
***
### FileDeleteForAllUsers
Parameters:
1. Path to the file
2. [Optional] 0 (default) to not include the default profile, 1 to include the default profile
3. [Optional] 0 (default) to not include the public profile, 1 to include the public profile

Returns:
* 0: Delete failed
* 1: Delete successfully

Example:  
```
('$FileDeleteForAllUsers(C:\temp\file.txt)$' == '1')

<FileDeleteForAllUsers Target="Documents\file.txt" IncludeDefaultProfile="false" IncludePublicProfile="false" />
```