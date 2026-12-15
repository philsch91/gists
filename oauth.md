# OAuth

## OpenID well-known endpoints
- https://auth-service-hostname/.well-known/openid-configuration

```
{
  "introspection_endpoint": "https://auth-service-hostname/oauth/token_info",
  "issuer": "https://auth-service-hostname/oauth/",
  "authorization_endpoint": "https://auth-service-hostname/oauth/authorize",
  "userinfo_endpoint": "https://auth-service-hostname/oauth/userinfo",
  "token_endpoint": "https://auth-service-hostname/oauth/token",
  "end_session_endpoint": "https://auth-service-hostname/oauth/logout",
  "revocation_endpoint": "https://auth-service-hostname/oauth/revoke",
  "response_types_supported": [
    "code",
    "id_token"
  ],
  "revocation_endpoint_auth_methods_supported": [
    "client_secret_post",
    "client_secret_basic"
  ],
  "grant_types_supported": [
    "authorization_code",
    "refresh_token",
    "client_credentials",
    "urn:ietf:params:oauth:grant-type:device_code",
    "urn:ietf:params:oauth:grant-type:jwt-bearer",
    "urn:ietf:params:oauth:grant-type:token-exchange"
  ],
  "scopes_supported": [
    "openid",
    "profile",
    "email",
    "groups",
    "absa",
    "ioda",
    "serv",
    "ku",
    "ws",
    "ma",
    "ra",
    "empl",
    "abs",
    "epac",
    "supervisor",
    "hrdata",
    "fndacl",
    "gidsid",
    "idpfa",
    "charging"
  ]
}
```

## Authorization Code Grant Flow

Token request:
```
{
    "client_id": "",
    "response_type": "code",
    "scope": "<scopes>",
    "redirect_uri": "<redirect-uri>",
    "state": "<redirect-uri>"
}
```

Login request:
```
{
    "username: "",
    "password": ""
}
```

Get token request:
```
{
    "authorization_code": "",
    "client_id": "",
    "client_secret": ""
}
```

### Windows Authorization Code Grant Flow
```
# 1
## cmd.exe
### CertHash(sha1) = Thumbprint
certutil -user -store My | findstr /i /c:"Subject:" /c:"Cert Hash(sha1)" /c:"NotAfter"
## powershell.exe
powershell -NoProfile -Command "Get-ChildItem Cert:\CurrentUser\My | Select Subject,SerialNumber,NotAfter,Thumbprint,HasPrivateKey | Format-List"

# 2
curl.exe -V | findstr /i schannel

# 3 login request
## for authorization code
curl.exe -Ss -i --cert "CurrentUser\MY\<cert-thumbprint>" "https://<authorization-endpoint>?response_type=code&client_id=<client-id>&redirect_uri=http%3A%2F%2Flocalhost%3A8085%2Fcallback&scope=openid%20profile%20email%20groups"

# 4 token request
curl.exe -Ss -X POST "https://<token-endpoint>" -u "<client-id>:<client-secret>" -d "grant_type=authorization_code" -d "code=<authorization-code>" --data-urlencode "redirect_uri=http://localhost:8085/callback"

# {"access_token":"","refresh_token":"","scope":"openid profile email groups","id_token":"","token_type":"bearer","expires_in":14400,"rt_expires_in":7776000}
```

## Implicit Code Grant Flow

Login request process returns `token` instead of `authorization_code` and no further get token request process.

Token request:
```
{
    "client_id": "",
    "response_type": "token",
    "scope": "<scopes>",
    "redirect_uri": "<redirect-uri>",
    "state": "<redirect-uri>"
}
```

Login request:
```
{
    "username: "",
    "password": ""
}
```

## Client Credential Grant Flow

No token and login request process (user interaction). Service to service authorization.
Only get token request. Can be used to test OIDC client ID and secret.

Get token request:
```
{
    "client_id": "",
    "client_secret": "",
    "grant_type": "token"
}
```

### Client Credential Grant Flow Examples

```
curl --location -X POST 'https://auth-service.tld/oauth/token' \
    --header 'Content-Type: application/x-www-form-urlencoded' \
    --data-urlencode 'client_id=<client_id>' \
    --data-urlencode 'client_secret=<client_secret>' \
    --data-urlencode 'grant_type=client_credentials'

// or
curl -iSs -X POST "https://auth-service.tld/oauth/token?client_id=<client-id>&client_secret=<client-secret>&grant_type=client_credentials" -H "Content-Type: application/x-www-form-urlencoded"
// or
// Microfocus Access Manager
curl -ikSs -X POST -H 'Content-Length: 0' --proxy "proxy.subdomain.tld:8888" -v "https://auth-service.tld/nidp/oauth/nam/token?client_id=<client-id>&client_secret=<client-secret>&grant_type=client_credentials"
```

## Resource Owner (Password) Grant Flow

Login request process replaced by get token request.

Token request:
```
{
    "client_id": "",
    "response_type": "code",
    "scope": "<scopes>",
    "redirect_uri": "<redirect-uri>",
    "state": "<redirect-uri>"
}
```

Get token request:
```
{
    "authorization_code": "",
    "client_id": "",
    "client_secret": "",
    "username": "",
    "password": "",
    "grant_type": "password"
}
```

## Token types

### id_token
- JWT format (non-opaque, encoded)
- Valid id_token = authenticated user
- Provides information about the session
- Contains claims for additional information for a client or app
- Contains claims about the identity of the user or resource owner
- scope = space separated string of identifiers specifying access privileges
- claims = key-value pair
- claims are grouped under scope
- id_token can be exchanged for an access_token from the token endpoint of an OAuth authorization server [RFC draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-token-exchange-12)

### access_token
- Bearer format (opaque)
- Valid access_token = resource access without further authentication
- Establish access to resource
- Optional JWT format [RFC draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-access-token-jwt-00)

```
{
    "iss": "https://authorization-server.example.com/",
    "sub": " 5ba552d67",
    "aud":   "https://rs.example.com/",
    "exp": 1544645174,
    "client_id": "s6BhdRkqt3_",
    "scope": "openid profile reademail"
   }
```

### refresh_token
- Opaque format
- long lived
- Valid refresh_token = obtain new access_token
