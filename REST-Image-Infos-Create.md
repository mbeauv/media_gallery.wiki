# Create an Image Info

Create an Image Info for the authenticated User in the Gallery specified.

**URL** : `/media_gallery/galleries/3/image_infos`

**Method** : `POST`

**Auth required** : YES

**Permissions required** : None

**URL Constraints**

- Gallery Id must be specified

**Data constraints**

- label: Label associated to the image
- description: An (optional) description for the image
- image: A Base 64 encoded image

**Data example** All fields must be sent.

```json
{
  "label": "this is a test",
  "image": "iVBORw0KGgoAAAANSU...="
}
```

## Success Response

**Condition** : If everything is OK and an Image Info with this name did not already exist.

**Code** : `201 CREATED`

**Content example**

```json
{
    "id": 3,
    "label": "this is a test",
    "galleryId": 3,
    "galleryName": "jdoe_gallery4",
    "description": null,
    "createdAt": "2018-03-04T12:31:41.374Z",
    "urls": {
        "thumb": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/thumb_photofile",
        "thumb_high": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/thumb_high_photofile",
        "banner_square": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/banner_square_photofile",
        "banner_main": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/banner_main_photofile",
        "thumb_tile": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/3/thumb_tile_photofile"
    }
}
```

## Error Responses

**Condition** : If an Image Info in this gallery already has the same label.

**Code** : `409 Conflict`

**Content** : `{
    "message": "Validation failed: ImageInfo with this label already exists."
}}`

### Or

**Condition** : User does not have right to create Image Info

**Code** : `403 Forbidden`

**Content example**

```json
{
    "name": [
        "Access Denied."
    ]
}
```
