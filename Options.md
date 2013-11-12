### Table of Contents
* [Required Options](#required-options)
  * [browse_button](#browse_button)
  * [url](#url)
* [Filters](#filters)
  * [filters](#filters) `{}`
     * [mime_types](#filters.mime_types) `[]`
     * [max_file_size](#filters.max_file_size) `0 (unlimited)`
     * [prevent_duplicates](#filters.prevent_duplicates) `false`
* [Control the Request](#control-the-request)
  * [headers](#headers) `undefined`
  * [multipart](#multipart) `true`
  * [multipart_params](#multipart_params) `undefined`
  * [max_retries](#max_retries) `0`
* [Chunk](#chunk) _Disabled by default_
  * [chunk_size](#chunk_size) `0 (disabled)`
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

Url of the server-side upload handler that will accept the files, do some security checks and finally move them to a destination folder. Might be relative or absolute.

<a name="filters" />
## Filters

<a name="filters" />
### filters
_Default:_ `{}`

Plupload comes with several built-in filters that provide a way to restrict a selection (or perhaps an upload) of files that do not meet specific requirements. These are:

* [mime_types](#filters.mime_types)
* [max_file_size](#filters.max_file_size)
* [prevent_duplicates](#filters.prevent_duplicates)

It is also possible to define [custom file filters](https://github.com/moxiecode/plupload/wiki/File-Filters).

<a name="filters.mime_types" />
### filters.mime_types
_Default:_ `[]`

By default any file type can be picked from file selection dialog (which is obviously a rarely desired case), so by supplying a `mime_types` filter one can constrain it to only specific file types.

For example to allow only images and zip archives:
```javascript
filters: {
	mime_types : [
		{ title : "Image files", extensions : "jpg,gif,png" },
		{ title : "Zip files", extensions : "zip" }
	]
}
```
`title` property will be used as a title for the filter, where supported.

Official format for the [accept](http://www.w3schools.com/tags/att_input_accept.asp) attribute,  where one can supply comma-separated list of mime types, is also supported (but the former one is _recommended_):

```javascript
filters: {
	mime_types : "image/*,application/zip"
}
```

Unfortunately browsers do not always interpret this option consistently (especially in `html5` runtime). For example, no matter what, Firefox will still allow to select any file type by default and optionally provide a file filters at the bottom of the selection dialog. In addition to this there are differences in the interpretation of the _accept_ attribute of `input[type="file"]` itself, for more information check: ["Although I specify file extension in filters, I still cannot pick it up in file dialog or drag and drop, why?"](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions#wiki-cannot-select-file-format) entry from our [FAQ](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions).

<a name="filters.max_file_size" />
### filters.max_file_size

_Default:_ `0 (unlimited)`

By default, file of any size is allowed to the queue. But it is possible to constrain it from the top with the `max_file_size` filter. It accepts numeric or formatted string values, e.g.: `204800` or `"204800b"` or `"200kb"`. 

If violated, triggers `Error` event with the code of `plupload.FILE_SIZE_ERROR`.

<a name="filters.prevent_duplicates" />
### filters.prevent_duplicates

_Default:_ `false`

If set to `true` the Plupload will not allow duplicates. Duplicates are detected by matching file's name and size.

If violated, triggers `Error` event with the code of `plupload.FILE_DUPLICATE_ERROR`.

<a name="control-the-request" />
## Control the Request

<a name="headers" />
### headers

A way to pass custom HTTP headers with each upload request. The option is simple set of key/value pairs of header names and their values.

* _Not supported by `html4` runtime._ 
* _Requires special operational mode in case of `flash` and `silverlight` runtimes._

<a name="multipart" />
### multipart
_Default:_ `true`

Whether to send the file as _multipart/form-data_ (default) or binary stream. The latter case is not supported by `html4` and is a bit troublesome in `flash` runtime. It also requires a special care on server-side. Here's an excerpt from our bundled `upload.php` for example:

```php
<?php
...
if (!$in = @fopen("php://input", "rb")) {
	die('{"jsonrpc" : "2.0", "error" : {"code": 101, "message": "Failed to open input stream."}, "id" : "id"}');
}
...
```

* _Not supported by `html4` runtime._ 
* _`flash` runtime requires the file to be read in memory first._

<a name="multipart_params" />
### multipart_params

Additional multipart fields to be passed along with each upload request. Each field can be represented by simple key/value pair or some nested arrays and/or objects. For example:

```javascript
multipart_params: {
	one: '1',
	two: '2',
	three: '3',
	object: {
		four: '4',
		five: '5'
	},
	array: ['6', '7', '8']
}
```

<a name="max_retries" />
### max_retries

_Default:_ `0 (no retries)`  

If `max_retries` is greater than `0`, upload will be retried that many times every time there is `plupload.HTTP_ERROR` detected. Be it complete file or a single [chunk](#chunk_size).

<a name="chunk" />
## Chunk
Plupload has a built-in support for chunking: file is split into chunks and uploaded part by part, and then reassembled back on the server. Obviously that requires some additional work on server side (see below). 

The whole concept of chunking might be a bit confusing - when you should use it and when you shouldn't, etc. We have the [entry in our FAQ](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions#wiki-when-to-use-chunking-and-when-not) about this.

<a name="chunk_size" />
### chunk_size 

_Default:_ `0 (disabled)`  

The size of each chunk in bytes. The value can be a number or a string with byte suffix, e.g.: `204800` or `"204800b"` or `"200kb"`. 

Each chunk is sent either as _multipart/form-data_ (default) or as _binary stream_, depending on the value of [multipart](#multipart) option. Additionally three arguments are sent with each chunk of data: 
* `chunks` - _the total number of chunks in the file_
* `chunk` - _the ordinal number of the current chunk in the set (starts with zero)_
* `name` - _the name of file (usually used to associate the chunk with the actual file)_

These arguments can then be used to reassemble the original file on server-side. In our [example of upload handler](https://github.com/moxiecode/plupload/blob/master/examples/upload.php) we simply append the chunks as they arrive to a temporary file. But in real world scenario you might want to store them as separate files and combine only after they all are uploaded. This way you will be able to monitor the state of each chunk, request reuploading of the failed one, resume paused or failed uploads, etc. 

There is an effort currently to build a [convenient server-side handler](https://github.com/moxiecode/plupload-handler-php) class, that will handle it all. We are going to translate it into various server-side languages once it's ready. You can [contribute](https://github.com/moxiecode/plupload/blob/master/readme.md#contribute) if you want and are proficient in - some :)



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
Usually you do not even need to care about this optionBy default, Plupload will try `html5` first.

<a name="file_data_name" />
### file_data_name `"file"`
Value of `file_data_name` will be used as the name for the actual file field in multipart request. So that in PHP, for example, you will be able to access it through: `$_FILES["file"]`. If for some reason you need it to be named differently, you can do it here.