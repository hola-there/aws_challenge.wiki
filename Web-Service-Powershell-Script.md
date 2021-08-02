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
9. 

