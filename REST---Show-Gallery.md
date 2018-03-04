# Show Gallery

Get the details of a gallery associated to the user.

**URL** : `/media_gallery/galleries/1`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

## Success Response

**Code** : `200 OK`

**Content examples**

For a Gallery with ID 28 on the local database where that User has saved an
email address and name information.

```json
{
    "id": 28,
    "name": "jdoe_gallery",
    "description": "stores images for joe doe",
    "nbImages": 2,
    "createdAt": "2018-03-02T14:13:19.805Z"
}
```

## Notes

* The user must have access rights to the gallery.
* A token used for authentication must be provided, the strategy used is yours.
