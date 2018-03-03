The media_gallery uses a straightforward REST mechanism.  Here are a few samples:

### Creating gallery

**Request (POST .../media_gallery/galleries)**
```json
{
    "gallery": {
        "description": "an updated text for description."		
    }
}
```
**Response**
```json
{
    "id": 1,
    "name": "jdoe_gallery",
    "description": "stores images for joe doe",
    "nbImages": 0,
    "createdAt": "2018-03-02T14:13:19.805Z"
}
```

#### Updating a gallery

```json
Request -> PUT .../media_gallery/galleries/1
{
  "name": "jdoe_gallery",
  "description": "stores images for joe doe"
}

Response ->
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

#### Deleting a gallery

```json
Request -> DELETE .../media_gallery/galleries/1
Response -> (Standard HTTP code, basically 200 or something equivalent)
```


