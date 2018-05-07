# Overview
CAST AIP to Highlight is used to analyze, in Highlight, source code that has previously been analyzed using AIP. To work properly the application must have at least one snapshot in the Application Analytics Dashboard (AAD).  This package includes a Jenkins plugin, allowing the automatic rescan of applications into Hightlight. 
  
## Target audience
This document is to be used by the CAST Delivery Specialist or onsite administrator.  The user will need a working knowledge of the onsite CAST AIP environment Jenkins and Highlight.  
## Summary
This document provides installation, deployment and usage instructions for the automation of transferring the CAST AIP deployed code to the Highlight system. Using CAST AIP to Highlight the user can first add an an application, run the Highlight automation process and finally upload the results to the Highlight web site. 
# Application On-board Requirements
* The application must be properly on-boarded into the CAST AIP system
* At least one snapshot, for the application, must exist in the CAST Application Analytics Dashboard (AAD).
* An active user account for both CAST AAD and Highlight
# Release History 
### CAST AIP 2 Hightlight Service
| Version  | Author | Description |
| ------------- | ------------- | ------------- |
| 1.0.0  | Nevin Kaplan  | Initial Version |
| 1.1.0  | Nevin Kaplan  | Security Update |
|  |  |  |

### CAST AIP 2 Hightlight Jenkins Plugin
| Version  | Author | Description |
| ------------- | ------------- | ------------- |
| 1.0.0  | Nevin Kaplan  | Initial Version |
|  |  |  |

# Use Cases
* Automate the creation of application in the Hightlight system
* Automate the analysis and upload of applictions in the Hightlight system
* Analyize and upload an application to Hightlight via the Jenkins CI system
# Compatibility
* CAST AIP Release: 8.1.x or better
* Highlight Release:  1.0 or better

# CAST AIP to Highlight Service
1. Download the [AIP2Highlight.zip](https://github.com/CAST-Extend/com.castsoftware.uc.aip2hl/blob/master/AIP2Highlight.zip) file containing both the AIP to Highlight service and Jenkins Plugin hpi file. 
1. Unpack the contents of the zip file onto a folder on the destination server
 ![](https://github.com/CAST-Extend/com.castsoftware.uc.aip2hl/blob/master/img/image001.png)
1. Update application.yaml file, located in the .\config folder.  This configuraiton file is divided into three parts, AAD, Highlight and CAST database.  Each section may need to be modified to fit the installation enviroment.  
>* AAD 
>* This section contains login information for the CAST Analytics Dashboard, which is used to retrieve the application list.
>* Highlight
>* This section contains information used to configure the Highlight dashboard and automation API.  The user will need access to create, update and upload applications into Highlight. 
>* Datasource
>* This section contains information on the CAST Database connection.  The tool is reading the database to locate the source code and needs to be able to access all CAST management schema's. 
4. The service is run using the runAIP2Highlight.bat file.  This file may need to be adjusted, depending on the server drive mapping and application.yaml configuration.
1. Install the service
>* Open an adminstrative command prompt 
>* goto the folder the AIP2HL.zip was unpacked to
>* run "AIP2Highlight.exe install"

# CAST AIP to Highlight Jenkins Plugin 
1. Login to Jenkins and go to the Manage Plugin screen (Manage Jenkins → Manager Plugins)
1. Go to the Advanced tab - Upload Plugin section
1. Click on the Choose File button and locate the castHLJenkinsPlugin.hpi file (this file is unpacked as part of the AIP2HL.zip)
1. Click the Upload button
1. If requested, restart Jenkins

# Usage 
There are two parts to this extension, a REST service and Jenkins plugin. All functionality, except Highight application creation, can be performed using either.

## AIP to Highlight Service 
The REST service can be access by making a REST call or via the build in web based front end.  It is used to create an application in Highlight portal, run the analysis and upload the results.  Using the front end the user is presented with a list of all applications available in the CAST Analyitics Dashboard and provided a means to first create the application in Hilight, then analalyze and upload the results to the Highlight dashboard.  

Before an application can be analyzed it must first be created.  This is accomplished using the "New" link found in the action column for each application. Once an application is created in Highlight a checkbox will be shown next to the application name.  To run an analysis check one or more of these checkboxes and click the Analyze button.  Now the application('s) will appear in the Analysis Progress list, showing the current step and status of the analysis. 

![](https://github.com/CAST-Extend/com.castsoftware.uc.aip2hl/blob/master/img/image002.png)

## REST functionality
| /ping| run a highlight analysis | 
| ------------- | -------------  |
|Method	| GET \| POST |
|Response |	{ code: int, message: "pong" } |

| /runHighlight| provides a simple means of testing connectivity to the service | 
| ------------- | -------------  |
|Method	| GET \| POST |
|Response | { code: int, message: { status: int, message: String } }

| /runStatus| provides information on the current stage and status of the analysis | 
| ------------- | -------------  |
|Method	| GET \| POST |
| Input | { runId: String } |
|Response | { code: int, message: { status: int, message: String } }

| /allApplications| List all available applications | 
| ------------- | -------------  |
|Method	| GET \| POST |
|Response | { code: int, message: { status: int, message: AADApplication[]} } }

## Jenkins Plugin
The Jenkins plugin allows an application to be run directly as part of a Jenkins job.  The application must already exist in the Highlight dashboard and the service running on a server with access to the CAST deployment folder.  To enable the use of the plugin select "AIP to Highghlight" from the job's "Add build step" button.  The user is then presented with a means to add the AIP to Highlight REST API URL and select an application to be analyzed.  If the list is not displayed, check the connection by clicking the "Test Connection" button.   
![](https://github.com/CAST-Extend/com.castsoftware.uc.aip2hl/blob/master/img/image004.png)
While running the analysis status will be displayed in the Jenkins console and on the AIP to Highlight console.  