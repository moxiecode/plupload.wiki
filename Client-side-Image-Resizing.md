### Table of Contents
* [Intro](#intro)
* [Options](#options)
* [Enable downsizing](#enable-downsizing)
* [Crop to the exact dimensions](#crop)
* [Drop JPEG quality](#drop-quality)
* [Strip JPEG meta headers](#strip-headers)
* [Limitations](#limitations)

### Intro
<a name="intro" />

Plupload supports manipulating images (jpegs and pngs) on client-side, which includes downsizing them, dropping their quality (for jpegs only) and stripping off the meta headers (for jpegs as well) - all to make them smaller in size and save the bandwidth. 

Might be very handy, when image is uploaded only to become a tiny avatar or similar. Currently it is not suitable for generating high-quality resized images (see [#707](https://github.com/moxiecode/plupload/issues/707)), since it is using a default algorithm for that (which I believe to be a so called [nearest neighbor interpolation](http://en.wikipedia.org/wiki/Nearest-neighbor_interpolation)). We are planning to adapt a [bilinear interpolation](http://en.wikipedia.org/wiki/Bilinear_interpolation) in coming releases though.

We are building up on [the code that we've written](https://gist.github.com/jayarjo/5836202#file-getting-started-01) for [[Getting Started]].

### Options
<a name="options" />

`resize` option is a compound object with some sub-options:

* `width` - if image is wider, it will be resized (if not specified, original image width will be used).
* `height` - if image is higher, it will be resized (if not specified original image height will be used).
* `crop` - whether to crop the image to the exact dimensions, rather than resize proportionally (default `false`).
* `quality` - quality of resulting JPEG (PNGs are not affected) (default `90`).
* `preserve_headers` - whether to preserve JPEG meta headers (PNGs are not affected), e.g.: _exif_, _gps_, _iptc_, etc (default `true`).

### Enable downsizing
<a name="enable-downsizing" />

To enable client-side downsizing we need to pass in `resize` option with new `width` and `height` (obviously resize is not the best name for the options, since currently we can only downsize). Since we are building up on [[Getting Started]] code, updated configuration should look something like this:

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

Plupload will take the larger side of the image and decrease it to fit the specified dimensions. The other side will be downsized proportionally.

It is worth to mention that having `resize` option in configuration doesn't mean that Plupload will be constrained to only images (there's another option for that). It simply means that if Plupload will encounter an image in the queue it will try to process it prior to uploading, according to the specified settings. All other file types will be uploaded as usual.