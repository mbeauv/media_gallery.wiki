# Delete an ImageInfo

Delete an ImageInfo from a Gallery that belongs to the user.

**URL** : `/media_gallery/galleries/1/image_infos/1`

**Method** : `DELETE`

**Auth required** : YES

**Permissions required** : User is owner of Gallery containing ImageInfo

**Data** : `{}`

## Success Response

**Condition** : If the ImageInfo exists.

**Code** : `204 NO CONTENT`

**Content** : `{}`

## Error Responses

**Condition** : If there was no ImageInfo available to delete.

**Code** : `404 NOT FOUND`

**Content** : `{}`

### Or

**Condition** : Authorized user is not owe of Gallery containing ImageInfo.

**Code** : `403 FORBIDDEN`

**Content** : `{}`


## Notes

* A token used for authentication must be provided, the strategy used is yours.
