Here is a possible list of improvements that could be made in the coming months:

## Configurable image dimensions
We use carrierwave and ImageMagick in the background.  Images are received in b64, converted to temp file locally, converted to various dimensions defined in the Carrierwave uploader and then stored in the S3.  The various dimensions are hardcoded in the ImageInfo class.  Obviously, this makes no sense in the medium (or even the short term).  We need a way to define the various forms that the images can take in a more dynamic way.  Probably the database, through a REST API. 

## Max Gallery Size
We need to impose limits on the size of a given gallery.  Either use number of images, total file size.

