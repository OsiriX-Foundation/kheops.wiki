Used to test the report provider configuration uri.

***URL*** : `/reportproviders/metadata`

**Method** : `POST`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Content-Type` : Must be : `application/x-www-form-urlencoded`

**Parameters**

* `url={url}`

**Success Response**

* **Status** : `200 OK`

If the url is not valid

```json
{
    "valid": false
}
```

If the url is valid

```json
{
    "valid": true,
    "jwks_uri": "https://reportprovider.kheops.online/certs",
    "token_endpoint_auth_method": "kheops_private_key_jwt",
    "token_endpoint_auth_signing_alg": "RS256",
    "redirect_uri": "https://reportprovider.kheops.online/report.html",
    "client_name": "Kheops Report Provider",
    "client_uri": "https://kheops.online",
    "contacts": [
        "contact@kheops.online"
    ]
}
```


**Error Response**

If the url is not set <br>

* **Status** : `400 Bad Request`
