1. Followed the following instructions from an AWS Support Page: https://aws.amazon.com/premiumsupport/knowledge-center/ec2-instance-access-s3-bucket/
1. Added webhook from the GitHub "served" branch to the S3 bucket: https://aws.amazon.com/quickstart/architecture/git-to-s3-using-webhooks/
    * That link led to this link to utilize a cloudformation template: https://aws-quickstart.github.io/quickstart-git2s3/
    * Had to determine the IPs used for Github's webhooks: 
        * https://api.github.com/meta
        * https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/about-githubs-ip-addresses
