I don't think we should let kubectl validate the certificate.
It should be the responsibility of api-server to validate the certificate, not the kubectl.

## Cause
The cause of this issue is that when authentication fails, api-server only sets a 401 status and a response body of "Unauthorized" and never returns the authentication error to the caller.

kubectl never uses this body. Instead it generates a fixed error message of "the server has asked for the client to provide credentials".

## Proposal
### api-server
Returns the authentication error in the response body when fail to authenticate to let the caller know what's the cause of authentication failure.

### kubectl
If authentication error occurs, print out the error message returns from api-server's response body.
For example:
error: You must be logged in to the server (Unauthorized: x509: certificate has expired or is not yet valid)

## Issue
Because the authentication is done by a chain of authentication request, it is possible multiply errors will occur, so you will see the following message if a invalid token is used for authentication:
`error: You must be logged in to the server (Unauthorized:  [invalid bearer token, [invalid bearer token, [invalid bearer token, invalid bearer token, malformed JWS, only 1 segments]]])`

## Question
2. Is there any security issue if the failure cause is returned to the caller?