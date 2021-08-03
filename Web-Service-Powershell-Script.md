1. Downloaded RDP connection script
- Image here -
2. Used the key created to access admin pass to login via RDP
3. Installed the Latest Version of Powershell 7 (via Powershell)
    * Source: 
        * https://docs.aws.amazon.com/powershell/latest/userguide/pstools-getting-set-up-windows.html
        * https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-7.1
4. Added an IAM Role for myself: https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html
    * Added a profile for my role on the instance: https://docs.aws.amazon.com/powershell/latest/userguide/specifying-your-aws-credentials.html#add-a-new-profile
5. Enabled `Always encrypt new EBS volumes`
6. Enabled `EC2 Serial Console access`
7. Deactivated access to IAM role from non-US Endpoints
    * Users should only have access from where they are normally located. So either VPN usage is needed or they need special temporary endpoint access depending on their role and situation.
8. Install AWSPowerShell on Windows PowerShell: https://docs.aws.amazon.com/powershell/latest/userguide/pstools-getting-set-up-windows.html#ps-installing-awswindowspowershell
9. Install IIS/Enabled the feature: 
    * Sources:
        * https://docs.microsoft.com/en-us/powershell/module/servermanager/install-windowsfeature?view=winserver2012r2-ps
        * https://www.ionos.com/help/server-cloud-infrastructure/server-administration/installing-iis-on-a-server-with-windows-server-minimal-installation/
10. Ensuring that Windows updates are downloaded and will inform the user: 
    * Sources:
        * https://docs.microsoft.com/de-de/security-updates/windowsupdateservices/18127499#windows-update-agent-environment-options-registry-keys
        * https://stackoverflow.com/questions/11993125/change-windows-updates-setting-with-powershell
11. Installing IISAdministration: https://docs.microsoft.com/en-us/powershell/module/iisadministration/?view=windowsserver2019-ps
12. Creating a new site: https://docs.microsoft.com/en-us/powershell/module/iisadministration/new-iissite?view=windowsserver2019-ps


* Added the design library noted in [built with (in the readme)](https://github.com/hola-there/aws_challenge#built-with) as a submodule: https://git-scm.com/book/en/v2/Git-Tools-Submodules
* Connected the "served" branch to the directory "**C:\ANCILE**"
* Submodules must be updated and pulled as well: 
    > Source: https://stackoverflow.com/questions/10054011/git-submodule-not-pulling-files-in-submodules
    ```
    git submodule init 
    git submodule update
    ```


 

