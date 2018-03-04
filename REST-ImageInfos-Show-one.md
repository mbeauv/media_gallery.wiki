# Show Gallery

Get the details of a gallery associated to the user.

**URL** : `/media_gallery/galleries/1/image_infos/1`

**Method** : `GET`

**Auth required** : YES

**Permissions required** : None

## Success Response

**Code** : `200 OK`

**Content examples**

For an ImageInfo with ID 28 on the local database.

```json
{
    "id": 28,
    "label": "this is a test",
    "galleryId": 1,
    "galleryName": "jdoe_gallery",
    "description": null,
    "createdAt": "2018-03-02T14:13:54.724Z",
    "urls": {
        "thumb": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/thumb_photofile",
        "thumb_high": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/thumb_high_photofile",
        "banner_square": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/banner_square_photofile",
        "banner_main": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/banner_main_photofile",
        "thumb_tile": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/thumb_tile_photofile"
    }
}
```

## Notes

* The user must have access rights to the ImageInfo.
* A token used for authentication must be provided, the strategy used is yours.
