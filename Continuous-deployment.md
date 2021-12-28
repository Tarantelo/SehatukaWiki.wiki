## Introduction
The goal of the documents is to describe how the process of building and deploying new versions of the app is being handled for both back-end and front-end.

## Back-end
We are using AWS Code Pipeline service to manage deploying new changes to Elastic Beanstalk application (the Ruby On Rails application), the pipeline is connected with the GitHub repository so any new commit pushed is being deployed directly. You can visit AWS pipeline service on the AWS console to take a look at the pipeline.

## Front-end mobile app
We are using a service called [codemagic](https://codemagic.io/) to manage deploying new app version. The deployment is not triggered automatically with every commit because building and deploying the app is a heavy process, unlike the backend app, and it takes around 25 minutes to finish so triggering the pipeline with every commit or branch merge is not feasible, but it is doable for sure, instead we can login to the dashboard and trigger the pipeline with one click whenever we need to deploy a new app version.

### Configurations
Codemagic configurations are saved in a file called "codemagic.yaml" which lives in the root of the react native project.
