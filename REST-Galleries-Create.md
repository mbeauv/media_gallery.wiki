# Create a Gallery

Create an Gallery for the authenticated User if the Gallery for that user does
not already exist. 

**URL** : `/media_gallery/galleries`

**Method** : `POST`

**Auth required** : YES

**Permissions required** : None

**Data constraints**

- name: Name of the gallery (must be unique for the user).
- description: A description of the purpose of the gallery.



**Data example** All fields must be sent.

```json
{
  "name": "jdoe_gallery",
  "description": "stores images for john doe"
}
```

## Success Response

**Condition** : If everything is OK and an Gallery didn't exist for this User.

**Code** : `201 CREATED`

**Content example**

```json
{
    "id": 3,
    "name": "jdoe_gallery",
    "description": "stores images for john doe",
    "nbImages": 0,
    "createdAt": "2018-03-04T11:56:26.792Z"
}
```

## Error Responses

**Condition** : If Gallery already exists for User.

**Code** : `409 Conflict`

**Content example** 
```json
{
    "message": "Validation failed: Name Gallery with this name already exists."
}
```

### Or

**Condition** : User does not have right to view gallery

**Code** : `403 Forbidden`

**Content example**

```json
{
    "message": "Access Denied"
}
```
