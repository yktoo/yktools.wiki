## Intro

This script can be used to prepare images for publishing on the web (or elsewhere). It supports image watermarking and direct upload into Google Photos (PicasaWeb). If the image contains description in its metadata, it is assigned to the picture in Picasa.

## Synopsis

`picasa-upload [options] pictures_dir [album_name]`

Where:
* `options` Any combination of the following:
  * `-B`  Do not add a black border to the image
  * `-D`  Do not delete the photos after uploading (leave them in the source directory)
  * `-R`  Do not resize photos to the default size
  * `-U`  Do not upload the photos to Picasa (implies `-D`)
  * `-W`  Do not watermark images
  * `-b`  Use black watermark instead of the default white one
  * `-s`  Use "small" watermark instead of the default one (better for smaller images)
* `pictures_dir` Path to directory with pictures to process
* `album_name` Name of the destination Picasa album. Mandatory unless `-U` is specified.

## Requires

* [ImageMagick](http://www.imagemagick.org/): `sudo apt-get install imagemagick`
* [googlecl](http://code.google.com/p/googlecl/): download and install the .deb package

## Usage examples

1. `picasa-upload ~/Pictures/blog "My blog"`  
Upload all the images from the `Pictures/blog` subdirectory (in the user's home directory) into the **My blog** Google Picasa album. Images are automatically watermarked, resized and framed.
2. `picasa-upload -U ~/Pictures`  
Watermark, resize and frame all the images from the `Pictures` subdirectory (in the user's home directory), but don't upload them anywhere. Watermarked image files have `.picasaweb` before the extension and reside in the same directory as the source image.
3. `picasa-upload -UWB ~/Pictures`  
The same as above, but the images are only resized.