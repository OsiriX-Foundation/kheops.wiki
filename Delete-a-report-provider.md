Used to delete a report provider for a given album. Only for an admin.

***URL*** : `/albums/{album_id}/reportproviders/{client_id}`

**Method** : `DELETE`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Success Response**

* **Status** : `204 No Content`

**Error Response**

If the user is not found <br>
If the album is not found <br>
If the client id is not found <br>

* **Status** : `404 Not Found`

If the user is not an admin <br>

* **Status** : `403 Forbidden`

