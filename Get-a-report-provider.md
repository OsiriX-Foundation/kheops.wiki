Used to get a report provider for a given album

***URL*** : `/albums/{album_id}/reportproviders/{client_id}`

**Method** : `GET`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Headers**

* `Accept` : If present, require that this value be `application/json`

**Success Response**

* **Status** : `200 OK`

```json
{
    "name": "a name",
    "url": "http://myreportprovider/.well-known/kheops-report-configuration",
    "client_id": "q9ZTMv3fW7ta0Npg1caGMF",
    "user": {
        "email": "titi@gmail.com",
        "sub": "c2fd0b66-dac4-4b98-9341-d4f3b303bd4e"
    },
    "created_time": "2019-05-10T08:20:23.038",
    "report_provider_info": {
        "info_1": "info 1",
        "info_2": "info 2"
    }
}
```

**Error Response**

If the user is not found <br>
If the album is not found <br>
If the client id is not found <br>

* **Status** : `404 Not Found`

