# Show Galleries

Get all the galleries associated to the current user.

**URL** : `/media_gallery/galleries/`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

## Success Response

**Code** : `200 OK`

**Content examples**

For a User with ID 26 on the local database where that User has saved an
email address and name information.

```json
[
    {
        "id": 26,
        "name": "jdoe_gallery",
        "nbImages": 2
    }
]
```

## Notes

* A token used for authentication must be provided, the strategy used is yours.
