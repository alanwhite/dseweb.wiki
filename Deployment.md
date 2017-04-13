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

### Errors
Currently the serverless supplied example doesn't work out of the box. Working to resolve

    
