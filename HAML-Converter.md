# Specification
This script is supposed to convert export files from Immucor MatchIT! and One Lambda Fusion to minimal HAML files.

# Development guide
* Install Visual Studio (with .net core and git support)
* Install AWS Toolkit for Visual Studio (not supporting VS for Mac, alternatively Virtual Box with a temporary Windows 10 image)
* Check out HAMLConverter project
  * Function.cs is the wrapper file triggered by AWS Lambda
  * Converter.cs contains the application logic
* Custom .net core 3.0 runtime required as the converter script uses recent libraries

# Deployment
AWS Toolkit extension for Visual Studio allows direct deployment to AWS account:
* Setup profile for AWS (access key, secret key, region) in Visual Studio
  * AWS account with API access (not console access) is required
* Select "Publish to AWS Lambda" on the project
* Keep settings (TODO: versioning)