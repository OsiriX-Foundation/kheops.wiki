Used to add an album to favorites. For adding an album, the calling user must be a member of the album.

***URL*** : `/albums/{album_id}/favorites`

**Method** : `PUT`

**Auth Required** : Authorization with a JWT Bearer token with the user as the *sub* claim.
The user must be a member of the album.

**Success Response**

* **Status** : `204 No Content`

**Error Response**

If the user is not found.<br>
If the album id does not exist.<br>
If the user is not a member of the album.

* **Status** : `404 Not Found`