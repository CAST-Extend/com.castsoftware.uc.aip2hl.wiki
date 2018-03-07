# Overview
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
| 1.0  | Nevin Kaplan  | Initial Version |
|  |  |  |

### CAST AIP 2 Hightlight Jenkins Plugin
| Version  | Author | Description |
| ------------- | ------------- | ------------- |
| 1.0  | Nevin Kaplan  | Initial Version |
|  |  |  |

# Use Cases
* Automate the creation of application in the Hightlight system
* Automate the analysis and upload of applictions in the Hightlight system
* Analyize and upload an application to Hightlight via the Jenkins CI system
# Compatibility
* CAST AIP Release: 8.1.x or better
* Highlight Release:  1.0 or better

# CAST AIP to Highlight Service
1. Download the AIP2Highlight.zip file containing both the AIP to Highlight service and Jenkins Plugin hpi file. 
1. Unpack the contents of the zip file onto a folder on the destination server