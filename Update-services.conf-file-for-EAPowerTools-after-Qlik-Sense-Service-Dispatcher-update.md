##Introduction

When a customer updates Qlik Sense, the services.conf file used by the Qlik Sense Service Dispatcher is overwritten,  This overwrite breaks EA PowerTools running through the service dispatcher.  To overcome this hurdle, we have developed a PowerShell script you can run to update the services.conf after performing an upgrade.  The script will add the powertool configuration information to the services.conf file and restart the service dispatcher.  Follow the instructions below to run the script.  
---

##Prerequisites
* Running unsigned PowerShell scripts from remote computers requires changing the execution policy for PowerShell. To determine the current execution policy setting, launch a PowerShell window and at the prompt enter get-executionpolicy -list to identify the current execution policy setting.  
---

##Instructions
1. Launch a Windows PowerShell window run as an administrator.


Navigate to the location of the EAPowerTools directory on the server where the PowerTools and Qlik Sense Service Dispatcher are installed.