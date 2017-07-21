## Proposal
Support for explicitly specifying the provider for api-server authentication which can be set:
    in the kubeconfig file ( provider: ***)
    by the kubectl CLI (–provider=***)
    by the HTTP header using curl (-H "Authn-Provider: ***") or other REST client.

## kubectl
### kubeconfig file
Add an optional "provider" field to the section of users/use in the kubeconfig file like the following.
```
users:
- name: userpass
  user:
    provider: keystone
    password: uXFGweU9l35qcif
    username: user
- name: kubernetes-admin
  user:
    provider: cert
    client-certificate-data: ****
    client-key-data: ****
```
Authentication Type|Provider|Comment
------------ | ------------- | -------------
basic auth|passwordfile,keystone|
token|serviceacount,bootstrap,tokenfile,webhook	 
client certificate|cert	 
auth-provider|oidc	

Auth-provider is supported by plugin. Currently there are 3 kinds: oidc, gcp, azure. All of them are authenticated by OIDCAuthenticator.
###kubectl-cmd
CLI of kubectl should support an optional "provider" option which can be passed to any command which communicates with api-server, e.g. kubectl get, kubectl create, kubectl delete, etc.
`kubectl -username=user --password=password --provider=passwordfile get all`

When accessing api-server by kubectl, a HTTP header of "Authn-Provider" will be added when authorization provider is set in the kubeconfig file or by CLI option.

Authorization provider can be saved to kubeconfig file by Sub-command of "config set-credentials":
`kubectl config set-credentials cluster-admin --provider=passwordfile --username=admin --password=uXFGweU9l35qcif`

### curl or other REST client
User can directly set Authn-Provider HTTP header when accessing api-server by curl or other REST client
`curl -i -k  https://10.245.251.155:6443/api/v1/namespaces/deflt/p-iods -H "Authorization: Basic $userPass" -H "Authn-Provider:passwordfile"`

##api-server
When HTTP header of "Authn-Provider" is provided, api-server will only use the corresponding Authenticator Request to handle the authentication during the authentication handling of union.unionAuthRequestHandler.

If there is no corresonding AuthenticatorRequest was found for the provider, an error will be thrown.
###Authenticator Registration
When Authenticator Requests are registered, they will be put into a map, taken the provider name as the key.
They will still be put into the slice to keep the compatibility.

Provider|Authenticator|Type
------------ | ------------- | -------------
proxy|requestHeaderAuthenticator|x509.Verifier
passwordfile|AuthenticatorFromBasicAuthFile|basicauth.Authenticator
keystone|AuthenticatorFromKeystoneURL|basicauth.Authenticator
cert|AuthenticatorFromClientCAFile|x509.Authenticator
tokenfile|AuthenticatorFromTokenFile|bearertoken.Authenticator
serviceacount|ServiceAccountAuthenticatorFromServiceAccountKeyFiles|bearertoken.Authenticator
bootstrap|BootstrapTokenAuthenticator|bearertoken.Authenticator
oidc|AuthenticatorFromOIDCIssuerURL|bearertoken.Authenticator 
webhook|WebhookTokenAuthenticator|bearertoken.Authenticator
loopback|loopbackTokenAuthenticator|bearertoken.Authenticator
### Authentication logic of union.unionAuthRequestHandler
The union.unionAuthRequestHandler's Authentication logic will be changed as the following:
If Authentication Provider Header is set, the corresponding Authenticator Request will be retrieved from HandlerMap and used for authentication,
If it is not found, then find out the group.AuthenticatedGroupAdder or union.unionAuthRequestHandler from the slice of Handlers and let it handle the authentication.
