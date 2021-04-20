Used to delete a webhook (and his history).

***URL*** : `/albums/{album_id}/webhook/{webhook_id}`

**Method** : `DELETE`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.

**Success Response**

* **Status** : `204 No Content`

**Error Response**

If the user is not an admin.

* **Status** : `403 Forbidden`

If the user is not found.<br>
If the album id does not exist.<br>
If the webhook id does not exist.<br>
If the user is not a member of the album.

* **Status** : `404 Not Found`