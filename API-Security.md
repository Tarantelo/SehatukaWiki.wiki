## Introduction
The goal of this document is to describe how we have achieved API security requirement so only authorized requests are able to access to the API, and the data of course.
To achieve this, we needed to introduce a new layer that holds all the authentication and authorization logic, and will allow or deny requests before it even reaches to the API server. This layer was implemented as an API Gateway on AWS, the following diagram will illustrate how the requests are handled.

![](https://sehatuka-docs.s3.eu-west-1.amazonaws.com/sehatuka_api+(1).png)

## Authorization
The authorization logic is implemented on the API Gateway layer, basically it checks if the notification token provided by the client is valid (it was actually generated from the mobile app), we can achieve that using an api endpoint provided by Google:
```
https://iid.googleapis.com/iid/info/{token}
```
If this check passed, the api gateway will proxy the request to the correct api server (based on the version) and then will get the response and return it to the client.

The logic is implemented as a lambda function and is is being called from an "authorizer" added to the API gateway configuration, the whole source code of the lambda function can be reviewed in AWS lambda service.
