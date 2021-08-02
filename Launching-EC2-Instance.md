Link to AWS Launch Wizard: https://us-east-2.console.aws.amazon.com/ec2/v2/home?region=us-east-2#LaunchInstanceWizard
<a href="https://github.com/hola-there/aws_challenge/blob/master/images/launch_instance_wizard.png"><img src="https://github.com/hola-there/aws_challenge/blob/master/images/launch_instance_wizard.png"></a>
Steps taken:
1. Search for `Microsoft Windows Server 2012 R2 Base`
<a href="https://github.com/hola-there/aws_challenge/blob/master/images/select%20windows%20server%202012%20r2%20base%20image.png"><img src="https://github.com/hola-there/aws_challenge/blob/master/images/select%20windows%20server%202012%20r2%20base%20image.png"></a>
2. Clicked "**Configure Instance Details**"
3. Took the following screenshots. Can discuss reasoning about how certain things are documented most likely and configured for new builds within [AWS CloudFormation](https://aws.amazon.com/cloudformation/) to reduce user error and ensure relatability in services being launched exactly as intended.

***

<a href="https://github.com/hola-there/aws_challenge/blob/master/images/important%20ec2%20launch%20options.png"><img src="https://github.com/hola-there/aws_challenge/blob/master/images/important%20ec2%20launch%20options.png"></a>

#### Assuming that each client gets their own AD or maybe some sort of hierarchy of access through the AWS AD solution:
<a href="https://github.com/hola-there/aws_challenge/blob/master/images/aws%20AD%20for%20windows.png"><img src="https://github.com/hola-there/aws_challenge/blob/master/images/aws%20AD%20for%20windows.png"></a>

#### Ensured storage is encrypted since HIPPA laws and multile clients are involved most of the time:
<a href="https://github.com/hola-there/aws_challenge/blob/master/images/added%20encrypted%20storage.png"><img src="https://github.com/hola-there/aws_challenge/blob/master/images/added%20encrypted%20storage.png"></a>

#### Tags are important so that it's clear which resources are needed for a specific client and metric filtering as well:
<a href="https://github.com/hola-there/aws_challenge/blob/master/images/added%20tags%20to%20make%20noticing%20things%20easier.png"><img src="https://github.com/hola-there/aws_challenge/blob/master/images/added%20tags%20to%20make%20noticing%20things%20easier.png"></a>

#### I am assuming that a jumpbox or a VPN is used to enable access if needed for the windows hosts:
<a href="https://github.com/hola-there/aws_challenge/blob/master/images/if%20and%20when%20rdp%20is%20allowed%20I%20am%20assuming%20it%20will%20be%20through%20the%20admin%20vpn%20or%20a%20jumpbox%20of%20sorts.png"><img src="https://github.com/hola-there/aws_challenge/blob/master/images/if%20and%20when%20rdp%20is%20allowed%20I%20am%20assuming%20it%20will%20be%20through%20the%20admin%20vpn%20or%20a%20jumpbox%20of%20sorts.png"></a>