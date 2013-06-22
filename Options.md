### Table of Contents
* [Required Options](#required-options)
  * [browse_button](#browse_button)
  * [url](#url)
* [Filter](#filter)
  * [filters](#filters) `[]`
  * [max_file_size](#max_file_size) `0 (unlimited)`
  * [prevent_duplicates](#prevent_duplicates) `false`
* [Control the Request](#control-the-request)
  * [headers](#headers) `undefined`
  * [multipart](#multipart) `true`
  * [multipart_params](#multipart_params) `undefined`
  * [max_retries](#max_retries) `0`
* [Chunk](#chunk) _Disabled by default_
  * [chunks](#chunks) `undefined`
      * [size](#chunks.size) `0 (disabled)`
      * [send_chunk_number](#send_chunk_number) `false`
  * [chunk_size](#chunk_size) `0 (disabled)` _Alias for [chunks.size](#chunks.size) (depricated)_
* [Client-Side Image Resize](#client-side-resize) _Disabled by default_
  * [resize](#resize) `undefined`
      * [width](#resize.width) _Defaults to original width of the image_
      * [height](#resize.height) _Defaults to original height of the image_
      * [quality](#resize.quality) `90`
      * [crop](#resize.crop) `false`
      * [preserve_headers](#resize.preserve_headers) `true`
* [Drag'n'Drop Files from the Desktop](#drag-and-drop-files) _Disabled by default_
  * [drop_element](#drop_element) `undefined`
* [Useful Options](#useful-options)
  * [multi_selection](#multi_selection) `false`
  * [required_features](#required_features) `undefined`
  * [unique_names](#unique_names) `false`
* [Optional](#optional)
  * [runtimes](#runtimes) `"html5,flash,silverlight,html4"`
  * [file_data_name](#file_data_name) `"file"`
  * [container](#container) _Defaults to a parent node of [browse_button](#browse_button)_
  * [flash_swf_url](#flash_swf_url) `"js/Moxie.swf"`
  * [silverlight_xap_url](#silverlight_xap_url) `js/Moxie.xap`

<a name="required-options" />
## Required Options
Plupload has only two required options: [browse_button](#browse_button) and [url](#url). The rest is optional. If any of these is missing, initialization will result in `Error` event with the code of `plupload.INIT_ERROR`.

<a name="browse_button" />
### browse_button
_Required_  

Almost any DOM element can be turned into a file dialog trigger, but usually it is either a button, actual file input or an image. Value for the option can be either a DOM element itself or it's _id_.

<a name="url" />
### url 
_Required_  

For upload procedure to work, you should have an upload handler on the server-side, which will accept the files, do some security checks on them and finally move them to a destination folder. In `url` you must specify it's URI, either relative or absolute.

<a name="filter" />
## Filter

<a name="filters" />
### filters
_Default:_ `[]`

By default any file type is allowed to be picked, which is obviously a rarely wanted feature. By supplying array of file types you can narrow the spectre down to only desired ones.

Accept only images and zip archives:
```javascript
filters : [
	{title : "Image files", extensions : "jpg,gif,png"},
	{title : "Zip files", extensions : "zip"}
]
```
`title` property will be used as a title for the filter, where supported.

Unfortunately browsers do not always interpret this option consistently (especially if `html5` runtime is chosen). For example, no matter what, Firefox will always make it possible to select any file type, and provide file type filters only in a drop-down box below, as if they were optional and not intended. Additionally the _accept_ attribute of the `input[type="file"]` element 'causes some problems, for more information on this check ["Although I specify file extension in filters, I still cannot pick it up in file dialog or drag and drop, why?"](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions#wiki-cannot-select-file-format) entry from our [FAQ](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions).

<a name="max_file_size" />
### max_file_size

_Default:_ `0 (unlimited)`

By default, file of any size may be added to the queue, if you want to constrain it, use `max_file_size`, it accepts either numeric or formatted values - e.g.: `204800` or `"204800b"` or `"200kb"`. 

_But_, in legacy browsers, that do not have support for `window.File` this option will cause `html4` runtime to fail and be ignored.

If violated, triggers `Error` event with the code of `plupload.FILE_SIZE_ERROR`.

<a name="prevent_duplicates" />
### prevent_duplicates

_Default:_ `false`

If set to `true`, Plupload will compare the files that are added to those that are already in the queue and if the match is found - having the same name and size, file will be ignored.

If violated, triggers `Error` event with the code of `plupload.FILE_DUPLICATE_ERROR`.

<a name="control-the-request" />
## Control the Request

<a name="headers" />
### headers

A way to pass custom HTTP headers with each upload request. Mere set of key/value pairs of header names and their values.

Not compatible with `html4` runtime. Requires special operational mode in case of `flash` and `silverlight` runtimes.

<a name="multipart" />
### multipart
_Default:_ `true`

Whether to send the file as _multipart/form-data_ or simple binary stream. The latter case requires special care at  server-side. Here's an excerpt from bundled `upload.php`:

```php
<?php
...
if (!$in = @fopen("php://input", "rb")) {
	die('{"jsonrpc" : "2.0", "error" : {"code": 101, "message": "Failed to open input stream."}, "id" : "id"}');
}
...
```

<a name="multipart_params" />
### multipart_params

Set of additional parameters to be passed along with each upload request. Each parameter should be represented by key/value pair. Arrays and objects are also supported. For example:





<a name="useful-options" />
## Useful Options

<a name="multi_selection" />
### multi_selection 
_Default_: `false`

By default, Plupload lets you select only one file from the browse dialog at a time. Setting `multi_selection` to `true`, will allow you to select multiple. 

_However_, this option is not compatible with `html4` runtime and will effectively exclude it from the list of potential runtime candidates (even if it is in the list, it will not be used).

<a name="notable-options" />
## Notable Options

<a name="runtimes" />
### runtimes `"html5,flash,silverlight,html4"`
Usually you do not even need to care about this optionBy default, Plupload will try `html5` first

<a name="file_data_name" />
### file_data_name `"file"`
Value of `file_data_name` will be used as the name for the actual file field in multipart request. So that in PHP, for example, you will be able to access it through: `$_FILES["file"]`. If for some reason you need it to be named differently, you can do it here.