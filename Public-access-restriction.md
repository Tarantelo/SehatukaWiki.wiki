
## Block public access for ASP.NET API
Direct access to the ASP.NET API should be blocked, and the API Gateway should be the only entity that can access the server, this was achieved on the IIS level, basically we are using basic auth to block all public access, and the API gateway injects the credentials when the request is proxied to the ASP.NET API, which means no one will be able to detect/track the credentials from the client side.
The name of the user created on the Windows machine to achieve this is "ApiGatewayAccess"

## Block public access for Rails API
Because the Rails API is deployed within the same VPC (Virtual Private Cloud), we can just block public access to the rails API and the API gateway will still have access to it.