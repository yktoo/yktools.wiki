Can be used to prepare images for publishing on the web (or anywhere else). It supports image watermarking and direct upload into [Google+](https://plus.google.com/) (a.k.a. Google Photos, a.k.a. [Google Picasa Web](https://picasaweb.google.com/)). If the image contains description in its metadata, it is propagated also to the uploaded picture.

By default every picture file is processed as follows:

1. The image is autorotated according to its Image Orientation EXIF tag, if needed.
2. If the image is bigger than 1600 pixels (the value is adjustable in the script header) by width or height, it is resized to fit this limit.
3. A watermark is applied at the lower bottom corner of the image.
4. A black frame is added outside of the image.
5. The prepared picture file is uploaded to Google+/Picasa.
6. The prepared (temporary) file is deleted.

Any of the above can be switched off by using options (see below).

## Synopsis

    picasa-upload [options] pictures_dir [album_name]

Where:

* `options` Any combination of the following:
    * `-B` Do not add a black border to the image
    * `-D` Do not delete the photos after uploading (leave them in the source directory). If this option is used, processed picture files, having `.picasaweb` in their names, will be created in the same directory where the source ones reside. Otherwise a temporary directory will be used.
    * `-R` Do not resize photos to the default size
    * `-U` Do not upload the photos to Google+/Picasa (implies `-D`)
    * `-W` Do not watermark images
    * `-b` Use black watermark instead of the default white one
    * `-d` Delete original (after successful processing)
    * `-s` Use "small" watermark instead of the default one (better for smaller images)
* `pictures_dir` Path to directory with pictures to process
* `album_name` Name of the destination Google+/Picasa album. Mandatory unless `-U` is specified.

## Requires

* [ImageMagick](http://www.imagemagick.org/):
  <pre>sudo apt-get install imagemagick</pre>

* [googlecl](http://code.google.com/p/googlecl/): download and install the .deb package.

## Configuration

Before first usage you have to review and update some variables defined at the top of the script:

    pic_size=1600                                                      # Max size of the pictures to upload
    file_watermark_white="$HOME/Pictures/Misc/dk-watermark-white.png"  # Default watermark file
    file_watermark_black="$HOME/Pictures/Misc/dk-watermark-black.png"  # Black watermark file
    file_watermark_small="$HOME/Pictures/Misc/dk-watermark-small.png"  # 'Small' watermark file
    picasa_owner="dmitry.kann"                                         # Owner of the Google+/Picasa account

You will also be offered to login to Google at first run.

## Usage examples

1. Upload all the images from the `Pictures/blog` subdirectory (in the user's home directory) into the `My blog` Google+/Picasa album. Images are automatically watermarked, resized and framed:
  <pre>picasa-upload ~/Pictures/blog "My blog"</pre>

2. Watermark, resize and frame all the images from the `Pictures` subdirectory (in the user's home directory), but don't upload them anywhere. Watermarked image files have the string `.picasaweb` inserted before the extension and reside in the same directory as the source image:
  <pre>picasa-upload -U ~/Pictures</pre>

3. The same as previous, but the images are only resized:
  <pre>picasa-upload -UWB ~/Pictures</pre>

## See also

* Script [source code](https://github.com/yktoo/yktools/blob/master/picasa-upload) on GitHub.
