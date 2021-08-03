1. Followed the following instructions from an AWS Support Page: https://aws.amazon.com/premiumsupport/knowledge-center/ec2-instance-access-s3-bucket/
1. ~~Added webhook from the GitHub "served" branch to the S3 bucket: https://aws.amazon.com/quickstart/architecture/git-to-s3-using-webhooks/~~
    * ~~That link led to this link to utilize a cloudformation template: https://aws-quickstart.github.io/quickstart-git2s3/~~
    * ~~Had to determine the IPs used for Github's webhooks:~~
        * ~~https://api.github.com/meta~~
        * ~~https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/about-githubs-ip-addresses~~
1. Ditched the option above for a native integration between aws and s3 buckets: https://medium.com/avmconsulting-blog/automate-static-website-deployment-from-github-to-s3-using-aws-codepipeline-16acca25ebc1
1. Had an issue with the codepipeline. So since I am using submodules to make management of my dependencies easier. I have to add a codebuild action to my codepipeline so that I can make sure that git submodules are also included/placed into the s3 bucket: https://stackoverflow.com/a/64163023
    * In order for the codepipeline to work with the buildspec.yml I added I had to add an additional IAM policy to the COdeBuild role that was created https://docs.aws.amazon.com/codepipeline/latest/userguide/troubleshooting.html#codebuild-role-connections