# exifclean

Strip the metadata out of an image — EXIF, text chunks, profiles — and keep the pixels.

## Install

```sh
pip install git+https://github.com/Alfredo-ctrl/exifclean.git
```

Needs Python 3.10+ and Pillow.

## Use it

```sh
# see what's inside, as JSON
exifclean photo.jpg --list

# strip it, save next to the original
exifclean photo.jpg
# -> photo_clean.jpg

# overwrite the original
exifclean photo.jpg --in-place
```

JPG, PNG and WebP. The orientation tag is applied before stripping, so the picture looks the same afterwards. Output is JSON, so it is easy to parse.

## Example: photos before posting

Phone photos carry the GPS coordinates of where they were taken, the camera model and the date. Before posting a photo to a class group or a Marketplace listing, check what it carries and strip it:

```sh
exifclean IMG_2041.jpg --list
exifclean IMG_2041.jpg
# -> IMG_2041_clean.jpg, same pixels, no location attached
```

What gets removed: GPS coordinates, camera make and model, date and time, PNG text chunks and embedded profiles. The pixels are untouched.

## Use it from Python

```python
from exifclean import clean, read_metadata

print(read_metadata("photo.jpg"))
clean("photo.jpg", output="photo_clean.jpg")
```

## License

See [LICENSE](LICENSE).
