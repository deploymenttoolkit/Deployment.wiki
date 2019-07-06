# Welcome to the DeploymentToolkit wiki!

**Note:  
The DeploymentToolkit is still under heavy development. Bugs are to be expected. Please report them [here](https://github.com/deploymenttoolkit/Deployment/issues).  
It is currently not recommended to use the DeploymentToolkit in production environments.  
Your feedback is also wanted. Please also report any suggestions [here](https://github.com/deploymenttoolkit/Deployment/issues).**

## Examples
See [Examples](https://github.com/deploymenttoolkit/Examples) for example deployments with the DeploymentToolkit.

## Fundamentals
The DeploymentToolkit was inspired by the [PSADT](https://psappdeploytoolkit.com/). The PSADT can be used to add user interaction to deployments. Sadly the PSADT can sometimes not automatically interact with the user session(s).  
So the DeploymentToolkit was born. The starting goals were as following:
* Enable user interaction for all deployments
* Add new functionalities like "Force logoff"
* Add extended logging functionalities
* Keep the extend-ability of the PSADT
* Central installation (no more PSADT in each package)
* XML based

The DeploymentToolkit uses a seperate TrayApp that runs inside the user session to display dialogs to the user.  
If the TrayApp is not running, then the DeploymentToolkit will try to start it inside the user session.
The TrayApp is running with user privileges. This also prevents the drawback of spawning elevated processes inside the user session.

Each deployment is "described" in an XML file. (See [Template](https://github.com/deploymenttoolkit/Examples/tree/master/0_Template)).  
This adds minimal overhead to each package. The XML was created to create easy to maintain packages.

## Documentation
See [CustomActions](CustomActions) on how to use CustomActions.  
See [CustomVariables](CustomVariables) on how to use CustomVariables.