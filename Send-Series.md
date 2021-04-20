This resource can be used by a user that has access to a series to send the series to another user.

**URL** : `/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/users/{user}`

**Method** : `PUT`

**Auth Required** : Requires an Access Token with a sub claim of a user that has access to the specified series, or an Access Token with the user as the sub claim.

**Success Response**

If the user bearer Access Token has a *sub* claim for a user with access to the series and the series was shared successfully.

* **Status** : `204 No Content`

If the bearer token belongs to the user to which the series is being added, and the SeriesInstanceUID is not known to the server.

* **Status** : `201 Created`

**Error Response**

If validation of the token fails:

* **Status** : `400 Bad Request`

If no authentication token is supplied: (Don't forget to return the WWW-authenticate header)

* **Status** : `401 Unauthorized`

If the bearer token does not give access to the SeriesInstanceUID, or if the user is trying to claim access to a SeriesInstanceUID that is already known to the *Authentication Server*.

* **Status** : `403 Forbidden`
