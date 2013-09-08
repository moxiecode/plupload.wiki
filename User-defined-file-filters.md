### Table of Contents
* [Adding standalone and reusable file filter](#reusable)
* [Not reusable, but simpler alternative](#simpler)

Plupload comes with a number of built-in filters that provide a way to restrict selection of files to those that meet specific requirements. These are: 
* [mime_types](https://github.com/moxiecode/plupload/wiki/Options#wiki-filters.mime_types) - a way to constrain file dialog to only specific file types, 
* [max_file_size](https://github.com/moxiecode/plupload/wiki/Options#wiki-filters.max_file_size) - do not let files of size larger than the maximum to the queue, and 
* [prevent_duplicates](https://github.com/moxiecode/plupload/wiki/Options#wiki-filters.prevent_duplicates) - ignore files of the same name and size.

Here is the typical usage case:

```javascript
filters: {
	mime_types : [
		{ title : "Image files", extensions : "jpg,gif,png" },
		{ title : "Zip files", extensions : "zip" }
	],
	max_file_size: "200mb",
	prevent_duplicates: true
}
```

However you might need more, for example restrict files by minimum size, or something even more fancier, like not allowing images that exceed specific resolution, etc. For this purpose (starting from version 2) we provide a way to define additional file filters, either via a dedicated static method - [plupload.addFileFilter()]() or - directly, hooking up on a handy _BeforeAdd_ event.

<a name="reusable" />
### Adding standalone and reusable file filter

The truth is that `plupload.addFileFilter()` is used by the Plupload itself to define its internal file filters. For example this is how a definition for the `max_file_size` looks like:

```javascript
plupload.addFileFilter('max_file_size', function(maxSize, file) {
	var undef;

	// Invalid file size
	if (file.size !== undef && maxSize && file.size > maxSize) {
		this.trigger('Error', {
			code : plupload.FILE_SIZE_ERROR,
			message : plupload.translate('File size error.'),
			file : file
		});
		return false;
	}
	return true;
}); 
```

And the is how you use it in your config:

```javascript
filters: {
        max_file_size: "200mb"
}
```

As you see a logic is pretty simple there - the callback for the filter receives two arguments: 
* _the value from the config (in the case above - `200mb`) and_ 
* _the file object that is being filtered._

You can do all kind of checks on the file object and return `true` if it meets the requirements and `false` if it - doesn't. If you return `false` the file will be filtered out and won't be added to the queue, although we still fire the _Error_ event with an appropriate error code and message - just in case someone wants to know if file was added or - no and - why.

Let's create a filter that will not allow files to the queue if they are smaller than a specific size and let's name it - `min_file_size`:

```javascript
plupload.addFileFilter('min_file_size', function(minSize, file) {
	var undef;

	// Invalid file size
	if (file.size !== undef && minSize && file.size < minSize) {
		this.trigger('Error', {
			code : plupload.FILE_SIZE_ERROR,
			message : plupload.translate('File size error.'),
			file : file
		});
		return false;
	}
	return true;
}); 
```

I bet, by now you could have come up with something like this yourself, but anyway - let's now leverage the power of our new filter in the config:

```javascript
filters: {
        min_file_size: "100kb"
}
```

From now on every file that is smaller than `100kb` will be filtered out.

This is how you define standalone and reusable file filter for the Plupload - every consequent Plupload instance on the page will be able to use it. You can even store it in a separate js file and include after Plupload.

<a name="simpler" />
### Not reusable, but simpler alternative

Another way to filter files is to hook up onto a _BeforeAdd_ event. This event is triggered for every selected file _before_ it is actually added to the queue. So it's a great place to do a custom checks and decide if the file meets specific requirements. If it - doesn't, you simply return `false` from the listener and file will be filtered out.

