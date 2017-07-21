I don't think we should let kubectl do the certificate expiry check.
It should be the responsibility of api-server to validate the certificate, not the kubectl's.

The cause of this issue is that when authentication fails, api-server only sets a 401 status and a response body of "Unauthorized" and never returns the authentication error to the caller.

kubectl never use this body, but generate a fixed error message of "the server has asked for the client to provide credentials".

My Proposal is:
- api-server

Returns the authentication error in the response body when fail to authenticate to let the caller know what's the cause of authentication failure.
- kubectl

If authentication error occurs, print out the error message returns from api-server's response body.
For example:
error: You must be logged in to the server (Unauthorized: x509: certificate has expired or is not yet valid)