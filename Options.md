### Table of Contents
* [Required Options](#required-options)
  * [browse_button](#browse_button)
  * [url](#url)
* [Filtering](#filtering)
  * [filters](#filters)
  * [max_file_size](#max_file_size) `0 (unlimited)`
  * [prevent_duplicates](#prevent_duplicates) `false`
* [Controlling the Request](#controlling-the-request)
  * [headers](#headers)
  * [multipart](#multipart) `true`
  * [multipart_params](#multipart_params)
  * [max_retries](#max_retries) `0`
* [Chunking](#chunking)
  * [chunks](#chunks) `disabled`
      * [size](#chunks.size) `0 (disabled)`
      * [send_chunk_number](#send_chunk_number) `false`
  * [chunk_size](#chunk_size) `0 (disabled)` _Alias for [chunks.size](#chunks.size) (depricated)_
* [Client-Side Image Resizing](#client-side-resize)
  * [resize](#resize)
      * [width](#resize.width)
      * [height](#resize.height)
      * [quality](#resize.quality) `90`
      * [crop](#resize.crop) `false`
      * [preserve_headers](#resize.preserve_headers) `true`
* [Useful Options](#useful-options)
  * [multi_selection](#multi_selection) `false`
* [Other Options](#notable-options)
  * [runtimes](#runtimes) `"html5,flash,silverlight,html4"`
  * [file_data_name](#file_data_name) `"file"`


<a name="useful-options" />
## Useful Options

<a name="multi_selection" />
### multi_selection `false`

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


