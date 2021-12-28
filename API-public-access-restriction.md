## Introduction
The goal of this document is to describe how the public access was been disabled so without going through the authentication layer explained [here](https://github.com/Tarantelo/SehatukaWiki/wiki/API-Security), it is impossible to access the API.

## Block public access for ASP.NET API
Direct access to the ASP.NET API should be blocked, and the API Gateway should be the only entity that can access the server, this was achieved on the Internet Information Services (IIS) level, basically we are using "basic auth" to block all public access, and the API gateway injects the credentials when the request is proxied to the ASP.NET API, which means no one will be able to detect/track the credentials from the client side.

### IIS details
The name of the user created on the Windows machine to achieve this is "ApiGatewayAccess", and the password can be found by looking at the API gateway configurations on the related AWS account.

## Block public access for Rails API
Looking at the system structure described [here](https://github.com/Tarantelo/SehatukaWiki/wiki/API-Security), we notice that the same configuration above (for the ASP.NET API) should be done for the Rails API, so we have configured "basic auth" for that server too, which is deployed using the AWS Elastic beanstalk service, and the API gateway also injects the credentials when the request is proxied to this API. We have used the same username and password of the windows server so it is easier to track these credentials, but it is not necessary to use the same credentials. The credentials are saved as environments variables in the AWS Elastic beanstalk application and can be configured there easily.