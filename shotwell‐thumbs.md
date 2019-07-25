Generate or forcibly regenerate thumbnail images used by the [Shotwell](https://wiki.gnome.org/Apps/Shotwell) photo manager program.

## Synopsis

    shotwell-thumbs [options]

Where:

* `<options>` is a combination of:
    * `-h`    Print out help message and exit
    * `-r`    Regenerate and overwrite thumbnail even if it exists
    * `-128`  Generate 128x128 thumbnail
    * `-360`  Generate 360x360 thumbnail

If neither `-128` nor `-360` is given, both sizes are (re)generated.

## Requires

* Obviously, the Shotwell application and its database
* `sqlite3` program installed:
    <pre>sudo apt install sqlite3</pre>

## Usage examples

```bash
# Generate all missing image thumbnails
shotwell-thumbs

# Forcibly regenerate all big (360 pixel) thumbnails
shotwell-thumbs -r -360
```

## See also

* Script [source code](https://github.com/yktoo/yktools/blob/master/shotwell-thumbs) on GitHub.
