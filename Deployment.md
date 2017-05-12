I use Travis-CI to automate from pushes to github, but fundamentally depend upon serverless.com and their great way of declaring the needed underlying infrastructure - especially for the AWS Lambda / Azure Function backends. 

The basic setup is:
- clone the repo down
- install serverless as per https://serverless.com/framework/docs/providers/aws/guide/installation/
- set up your AWS credentials
- set up your Auth0 credentials, back end URLs, (environment.js) otherwise you're authenticating your instance with my users!
- npm install to register the local serverless plugin
- run gulp - with no flags builds for the dev stage
- serverless deploy
- serverless syncToS3
- serverless DomainName

### Staging
To ensure the contents of /build point to the correct resources
- gulp --stage=dev|prod

To deploy any changes to the definition of the dev or prod stages
- sls deploy --stage=dev|prod 

To deploy the contents of /build
- sls syncToS3 --stage=dev|prod

Currently no safeguards prevent copying a /build that was constructed for dev into the prod cloud stack ... warning!

### Errors
Currently the serverless supplied example doesn't work out of the box. Working to resolve

    