The media_gallery uses a straightforward REST mechanism.  Here are a few samples:

## Galleries

### Creating gallery

**Request (POST .../media_gallery/galleries)**
```json
{
  "gallery": {
    "name": "jdoe_gallery",
    "description": "stores images for john doe"
  }
}
```
**Response**
```json
{
  "id": 1,
  "name": "jdoe_gallery",
  "description": "stores images for john doe",
  "nbImages": 0,
  "createdAt": "2018-03-03T02:39:23.908Z"
}
```

### Updating a gallery

**Request (PUT .../media_gallery/galleries/1)**

```json
{
  "name": "jdoe_gallery",
  "description": "stores images for joe doe"
}
```
**Response**
```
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

**Request (DELETE .../media_gallery/galleries/1)**
```json
Nothing
```
**Response**
```json
Nothing
```

### Viewing a gallery

**Request (GET .../media_gallery/galleries/1)**

**Response**

```json
{
    "id": 1,
    "name": "jdoe_gallery",
    "description": "stores images for joe doe",
    "nbImages": 2,
    "createdAt": "2018-03-02T14:13:19.805Z"
}
```

### Viewing all galleries

**Request (GET .../media_gallery/galleries)**

```json
Nothing
```

**Response**
```json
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
TBD

**Response**
TBD

### Viewing one image info

**Request**
TBD

**Response**
TBD
