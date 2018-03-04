# Delete a Gallery

Delete a Gallery of the Authenticated User if they are the owner.

**URL** : `/media_gallery/galleries/1`

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : User is owner of the Gallery

**Data** : `{}`

## Success Response

**Condition** : If the Account exists.

**Code** : `204 NO CONTENT`

**Content** : `{}`

## Error Responses

**Condition** : If there was no Gallery available to delete.

**Code** : `404 NOT FOUND`

**Content** : `{}`

### Or

**Condition** : Authorized user is not owe of Gallery at URL.

**Code** : `403 FORBIDDEN`

**Content** : `{}`


## Notes

* Will remove all images that exist for this Gallery.
