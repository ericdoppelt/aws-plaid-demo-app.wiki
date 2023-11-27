# CaseSwift Dev Setup

## AWS Console Login\
URL: https://719017127741.signin.aws.amazon.com/console \
Account ID: 719017127741\
Username: amplify-dev\
Password: Glazebrook1913

## [Amplify](https://us-east-1.console.aws.amazon.com/amplify/home?region=us-east-1#/) - Building + Deploying the UI

- To deploy code, push to the main branch in GitHub. 
If the build fails (as seen below), you can view the error message by clicking "Download" -> "Build Logs" underneath the "Build" tab. If the build succeeds, you can view it [here](https://main.d182905k7wg12.amplifyapp.com/).
<img width="1364" alt="unknown" src="https://github.com/ericdoppelt/aws-plaid-demo-app/assets/22645038/5abd5733-6bbe-4a86-b029-23dc645fb538">

- To compile locally, run npm run build in the frontend directory. 
We are currently unable to get past logging in when developing locally.

## [Lambda](https://us-east-1.console.aws.amazon.com/lambda/home?region=us-east-1#) - Deploying the Backend
- To deploy new backend code, click: aws-plaid-demo-app-ApiFunction-V8oDzxk12frN. Then, scroll down to the code tab, and you can copy in new code and then press "Deploy".
<img width="1587" alt="unknown" src="https://github.com/ericdoppelt/aws-plaid-demo-app/assets/22645038/3c9c53b8-4c42-435d-9998-6a3d4ccaf7ef">

## [CloudWatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups) - Viewing Backend Logs
- To view logs, click aws-plaid-demo-app-ApiFunction-V8oDzxk12frN. Then, scroll down to log streams, and click the most recent one.

## React Local Server - Local Development
- Make sure you have the latest LTS Version of [NodeJS](https://nodejs.org/en/) (currently 20.10.0) installed on your computer.
- You'll have to install [the Amplify CLI](https://docs.amplify.aws/javascript/tools/cli/start/set-up-cli/) globally
- After that's been installed, from the top-level directory, cd into the /frontend folder
- Configure AWS Amplify CLI by running ```amplify configure```
- This command **might** open a window where it guides you to create a new IAM user. Do not create a new IAM user. Instead exit this window. When the command prompts you for an access key and secret, enter the following:

- Access key: 
```
AKIA2O2GCV46VOUCA3VL
```
- Secret access key: 
```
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
```
- Additionally, it will prompt you for a default region. Enter the following
```
us-east-1
```
- After configuration completes, run the following command ```amplify pull```

- This concludes the one-time setup. Run ```npm run start``` to launch the project.


