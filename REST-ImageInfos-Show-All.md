# Show ImageInfos

Get all the ImageInfos associated to the specified Gallery.

**URL** : `/media_gallery/galleries/3/image_infos`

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
        "id": 3,
        "label": "this is a test",
        "urls": {
            "thumb": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/thumb_photofile",
            "thumb_high": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/thumb_high_photofile",
            "banner_square": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/banner_square_photofile",
            "banner_main": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/banner_main_photofile",
            "thumb_tile": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/thumb_tile_photofile"
        }
    }
]
```

## Notes

* A token used for authentication must be provided, the strategy used is yours.
