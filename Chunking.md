### Table of Contents
* [Some insight](#some-insight)
* [Configuration](#configuration)
* [Events](#events)
* [Server-side handling](#server-side)

<a name="some-insight" />

### Some insight

Plupload has a built-in support for chunking, although it is disabled by default. What happens when it is activated, is that instead of sending a complete file, Plupload splits it into chunks of predefined size and uploads them one by one to be reassembled back to a complete file on a server-side. Obviously such procedure requires some [additional care](#server-side) from upload handler ([see below](#server-side)). 

Check: ["When to use chunking and when not?"](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions#wiki-when-to-use-chunking-and-when-not) from our [FAQ](https://github.com/moxiecode/plupload/wiki/Frequently-Asked-Questions) for a bit of history and theory behind the chunking feature in Plupload.

<a name="configuration" />

### Configuration

We will build up on a code from [Getting Started](https://github.com/moxiecode/plupload/wiki/Getting-Started#wiki-full-example), all we need to add though is only a `chunk_size` option:

```javascript
var uploader = new plupload.Uploader({
    browse_button: 'browse', // this can be an id of a DOM element or the DOM element itself
    url: 'upload.php',
    chunk_size: '200kb',
    max_retries: 3
});
```

`chunk_size` accepts either a size in bytes or a formatted string, e.g: `204800` or `"204800b"`` or "200kb"`.

<a name="events" />

### Events

Each uploaded chunk triggers _ChunkUploaded_ event if upload was successful and _Error_ (`plupload.HTTP_ERROR`) if upload failed for some reason. Additionally if `max_retries` option is set and is bigger than `0`, which is default, chunk will be re-uploaded that many times in case of failure, before it actually results in _Error_ event.

_ChunkUploaded_ is similar to _FileUploaded_ event. The only real difference is that the former relates to a part of the file and contains some additional properties in a third argument:

```javascript
uploader.bind('ChunkUploaded', function(up, file, info) {
     // do some chunk related stuff
});
```

`info` contains the following properties: 

* `offset` - chunk offset in bytes from the beginning of the file
* `total` - full file size
* `status` - HTTP status code (e.g. 200)
* `response` - full server response in text form
* `responseHeaders` - HTTP response headers (in some cases might be empty, for example in `html4` runtime)

<a name="server-side" />

### Server-side handling

Each chunk is sent either as _multipart/form-data_ (default) or as _binary stream_, depending on the value of [multipart](#multipart) option. Additionally three arguments are sent with each chunk of data: 

* `chunks` - _the total number of chunks in the file_
* `chunk` - _the ordinal number of the current chunk in the set (starts with zero)_
* `name` - _the name of file (usually used to associate the chunk with the actual file)_

These arguments can then be used to reassemble the original file on server-side. In our [example of upload handler](https://github.com/moxiecode/plupload/blob/master/examples/upload.php) we simply append the chunks as they arrive to a temporary file. This is how you handle it in PHP for example:

```php
<?php

if (empty($_FILES) || $_FILES['file']['error']) {
	die('{"OK": 0, "info": "Failed to move uploaded file."}');
}

$chunk = isset($_REQUEST["chunk"]) ? intval($_REQUEST["chunk"]) : 0;
$chunks = isset($_REQUEST["chunks"]) ? intval($_REQUEST["chunks"]) : 0;

$fileName = isset($_REQUEST["name"]) ? $_REQUEST["name"] : $_FILES["file"]["name"];
$filePath = "uploads/$fileName";


// Open temp file
$out = @fopen("{$filePath}.part", $chunk == 0 ? "wb" : "ab");
if ($out) {
	// Read binary input stream and append it to temp file
	$in = @fopen($_FILES['file']['tmp_name'], "rb");

	if ($in) {
		while ($buff = fread($in, 4096))
			fwrite($out, $buff);
	} else
		die('{"OK": 0, "info": "Failed to open input stream."}');

	@fclose($in);
	@fclose($out);

	@unlink($_FILES['file']['tmp_name']);
} else
	die('{"OK": 0, "info": "Failed to open output stream."}');


// Check if file has been uploaded
if (!$chunks || $chunk == $chunks - 1) {
	// Strip the temp .part suffix off 
	rename("{$filePath}.part", $filePath);
}

die('{"OK": 1, "info": "Upload successful."}');
```

_Notice_ that this code is written so that it can successfully handle upload with or without chunking.

[Gist](https://gist.github.com/jayarjo/5846629) for the client-side code, and [gist](https://gist.github.com/jayarjo/5846636) for - server-side.

In real world scenario you might want to store the chunks as separate files and combine them only after all of them are uploaded. This way you will be able to monitor the state of each chunk, request reuploading of the failed one, resume paused or failed uploads, etc. 

There is an effort currently to build a [convenient server-side handler](https://github.com/moxiecode/plupload-handler-php) class, that will handle it all. We are going to translate it into various server-side languages once it's ready. You can [contribute](https://github.com/moxiecode/plupload/blob/master/readme.md#contribute) if you want and are proficient in - some :)