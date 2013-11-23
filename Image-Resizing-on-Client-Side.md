### Table of Contents
* [Intro](#intro)
* [Options](#options)
* [Enable image resizing](#enable-resizing)
* [Crop to exact dimensions](#crop)
* [Decrease quality](#drop-quality) `JPEGs only`
* [Strip meta headers](#strip-headers) `JPEGs only`
* [Limitations](#limitations)

### Intro
<a name="intro" />

Plupload supports manipulating images (JPEGs and PNGs) on client-side, which includes downsizing them, dropping their quality (for JPEGs only) and stripping off the meta headers (for JPEGs only as well) - all to make them smaller in size and save the bandwidth. 

Might be very handy, when image is uploaded only to become a tiny avatar, etc. Currently it is not suitable for generating high-quality images (see [#707](https://github.com/moxiecode/plupload/issues/707)), because it is using a default algorithm (apparently a so called [nearest neighbor interpolation](http://en.wikipedia.org/wiki/Nearest-neighbor_interpolation)) for resizing. We are planning to adapt a [bilinear interpolation](http://en.wikipedia.org/wiki/Bilinear_interpolation) algorithm in the nearest releases.

Lets build up on [the code](https://gist.github.com/jayarjo/5836202#file-getting-started-01) that we wrote for [[Getting Started]].

### Options
<a name="options" />

`resize` option is a compound object with some sub-options:

* `width` - if image is wider, it will be resized (if not specified, original image width will be used).
* `height` - if image is higher, it will be resized (if not specified original image height will be used).
* `crop` - whether to crop the image to the exact dimensions, rather than resize proportionally (default `false`).
* `quality` - quality of resulting JPEG (PNGs are not affected) (default `90`).
* `preserve_headers` - whether to preserve JPEG meta headers (PNGs are not affected), e.g.: _Exif_, _Gps_, _IPTC_, etc (default `true`).

### Enable resizing
<a name="enable-resizing" />

To enable resizing on the client-side we need to pass in `resize` option with new `width` and `height` (obviously _resize_ is not the best name for the option, since currently we can only downsize). Because we are building up on [[Getting Started]] code, updated configuration should look something like this:

```javascript
var uploader = new plupload.Uploader({
	browse_button: 'browse', // this can be an id of a DOM element or the DOM element itself
	url: 'upload.php',
	resize: {
		width: 100,
		height: 100	
	}
});
```

Plupload will take the larger side of the image and decrease it to fit the specified dimensions. The other side will be resized proportionally.

It is worth to mention that having `resize` option in configuration doesn't mean that Plupload will be constrained to images only (there's another option for that). It simply means that if Plupload will encounter an image in the queue it will try to process it prior to uploading (if it meets the [requirements](#limitations)), according to the specified settings. All other file types will be uploaded as usual.

### Crop to exact dimensions
<a name="crop" />

By default image will be resized proportionally, using the larger side as maximum. If you want to crop an image to fit the exact dimensions, you need to set the `crop` sub-option to _true_ (default `false`):

```javascript
resize: {
	width: 100,
	height: 100,
	crop: true
}
```

Configuration like this will make sure that image will be center-cropped to 100x100 before it is actually uploaded. 

### Decrease quality `JPEGs only`
<a name="drop-quality" />

`quality` sub-option can be used with other resizing options or without them, since sometimes it might be required to decrease the images size without changing its dimensions. Hence it can be:

```javascript
resize: {
	width: 100,
	height: 100,
	crop: true,
	quality: 70
}
```

as well as simply:

```javascript
resize: {
	quality: 70
}
```

It is worth to mention once more that this is applicable only to JPEGs, since PNG is lossless format and doesn't understand quality gradations.

### Strip meta headers `JPEGs only`
<a name="strip-headers" />

It is normal for JPEGs to have meta headers inside: _Exif_, _Gps_, _IPTC_, etc. Usually you would want them to survive the resizing operation and that's what happens by default. But when you do not care about _exif_ and such and all you need is the smallest possible file size, you might want them to be removed:

```javascript
resize: {
	preserve_headers: false
}
```

You might save some additional bytes with this. If meta headers contain _Orientation_ tag, image will be auto-rotated accordingly.

### Limitations
<a name="limitations" />

Obviously client-side and specifically browser environment cannot be as powerful (not yet at least) as the server-side might be. So somewhere there must be a limitation on the resolution that might be handled in the browsers or their add-ons. We assume it to be **6500** by **6500** pixels (about 42MP). I say assume, because there's no way to figure out the actual top line or detect when browser (or it's add-on) runs out of memory - if this happens it simply hangs (the best case). So we came up with the safe margin, where browser can still reliably operate (read - breathe) and if either side of the image is larger than that margin, Plupload will simply bail out and upload the image as is, without any tampering.