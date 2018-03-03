The media_gallery uses a straightforward REST mechanism.  Here are a few samples:

## Galleries

### Creating gallery

**Request**
```json
POST .../media_gallery/galleries
{
  "gallery": {
    "name": "jdoe_gallery",
    "description": "stores images for john doe"
  }
}
```
**Response**
```json
200 OK
{
  "id": 1,
  "name": "jdoe_gallery",
  "description": "stores images for john doe",
  "nbImages": 0,
  "createdAt": "2018-03-03T02:39:23.908Z"
}
```

### Updating a gallery

**Request**

```json
PUT .../media_gallery/galleries/1
{
  "name": "jdoe_gallery",
  "description": "stores images for joe doe"
}
```
**Response**
```
200 OK
{
    "id": 1,
    "ownable_id": 1,
    "ownable_type": "User",
    "description": "an updated text for description.",
    "name": "jdoe_gallery",
    "created_at": "2018-03-01T14:20:48.117Z",
    "updated_at": "2018-03-01T14:21:38.612Z"
}
```

### Deleting a gallery

**Request **
```json
DELETE .../media_gallery/galleries/1
```
**Response**
```json
200 OK
```

### Viewing a gallery

**Request**
```json
GET .../media_gallery/galleries/1
```

**Response**

```json
200 OK
{
    "id": 1,
    "name": "jdoe_gallery",
    "description": "stores images for joe doe",
    "nbImages": 2,
    "createdAt": "2018-03-02T14:13:19.805Z"
}
```

### Viewing all galleries

**Request**

```json
GET .../media_gallery/galleries
```

**Response**
```json
200 OK
[
  {
    "id": 1,
    "name": "jdoe_gallery",
    "nbImages": 2
  }
]
```

## Image Info

### Creating an image info

**Request**
TBD

**Response**
TBD

### Updating an image info

**Request**
TBD

**Response**
TBD

### Deleting an image info

**Request**
TBD

**Response**
TBD

### Viewing all image infos

**Request**
```json
GET .../media_gallery/galleries/1/image_infos
```

**Response**
```json
200 OK
[
    {
        "id": 2,
        "label": "this is a test",
        "urls": {
            "thumb": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/2/thumb_photofile",
            "thumb_high": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/2/thumb_high_photofile",
            "banner_square": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/2/banner_square_photofile",
            "banner_main": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/2/banner_main_photofile",
            "thumb_tile": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/2/thumb_tile_photofile"
        }
    },
    {
        "id": 1,
        "label": "this is a test",
        "urls": {
            "thumb": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/thumb_photofile",
            "thumb_high": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/thumb_high_photofile",
            "banner_square": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/banner_square_photofile",
            "banner_main": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/banner_main_photofile",
            "thumb_tile": "https://gallery2018.s3.amazonaws.com/uploads/media_gallery/image_info/image/1/thumb_tile_photofile"
        }
    }
]
```

### Viewing one image info

**Request**
TBD

**Response**
TBD
