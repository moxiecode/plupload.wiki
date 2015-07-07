_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Uploader-method)
* [Properties](#properties)
	* [id](#id-property) 
	* [state](#state-property) 
	* [features](#features-property) 
	* [runtime](#runtime-property) 
	* [files](#files-property) 
	* [settings](#settings-property) 
	* [total](#total-property) 
* [Methods](#methods)
	* [init()](#init--method) 
	* [setOption(option, [value])](#setOption-optionvalue-method) 
	* [getOption([option])](#getOption-option-method) 
	* [refresh()](#refresh--method) 
	* [start()](#start--method) 
	* [stop()](#stop--method) 
	* [disableBrowse(disable)](#disableBrowse-disable-method) 
	* [getFile(id)](#getFile-id-method) 
	* [addFile(file, [fileName])](#addFile-filefileName-method) 
	* [removeFile(file)](#removeFile-file-method) 
	* [splice(start, length)](#splice-startlength-method) 
	* [trigger(name, Multiple)](#trigger-nameMultiple-method) 
	* [hasEventListener(name)](#hasEventListener-name-method) 
	* [bind(name, func, scope)](#bind-namefuncscope-method) 
	* [unbind(name, func)](#unbind-namefunc-method) 
	* [unbindAll()](#unbindAll--method) 
	* [destroy()](#destroy--method) 
* [Events](#events)
	* [Init](#Init-event)
	* [PostInit](#PostInit-event)
	* [OptionChanged](#OptionChanged-event)
	* [Refresh](#Refresh-event)
	* [StateChanged](#StateChanged-event)
	* [Browse](#Browse-event)
	* [FileFiltered](#FileFiltered-event)
	* [QueueChanged](#QueueChanged-event)
	* [FilesAdded](#FilesAdded-event)
	* [FilesRemoved](#FilesRemoved-event)
	* [BeforeUpload](#BeforeUpload-event)
	* [UploadFile](#UploadFile-event)
	* [UploadProgress](#UploadProgress-event)
	* [ChunkUploaded](#ChunkUploaded-event)
	* [FileUploaded](#FileUploaded-event)
	* [UploadComplete](#UploadComplete-event)
	* [Error](#Error-event)
	* [Destroy](#Destroy-event)

## Constructor
<a name="Uploader-settings-method" />
### [Uploader(settings)](/moxiecode/plupload/blob/master/src/plupload.js#L693 "Defined at: src/plupload.js:693") 



__Arguments__

* **settings** `Object`  
For detailed information about each option check documentation.
	* **browse_button** `String|DOMElement`  
	id of the DOM element or DOM element itself to use as file dialog trigger.
	* **url** `String`  
	URL of the server-side upload handler.
	* **[chunk_size=0]** `Number|String`  
	Chunk size in bytes to slice the file into. Shorcuts with b, kb, mb, gb, tb suffixes also supported. `e.g. 204800 or "204800b" or "200kb"`. By default - disabled.
	* **[send_chunk_number=true]** `Boolean`  
	Whether to send chunks and chunk numbers, or total and offset bytes.
	* **[container]** `String|DOMElement`  
	id of the DOM element or DOM element itself that will be used to wrap uploader structures. Defaults to immediate parent of the `browse_button` element.
	* **[drop_element]** `String|DOMElement`  
	id of the DOM element or DOM element itself to use as a drop zone for Drag-n-Drop.
	* **[file_data_name="file"]** `String`  
	Name for the file field in Multipart formated message.
	* **[filters={}]** `Object`  
	Set of file type filters.
		* **[mime_types=[]** `Array`  
		List of file types to accept, each one defined by title and list of extensions. `e.g. {title : "Image files", extensions : "jpg,jpeg,gif,png"}`. Dispatches `plupload.FILE_EXTENSION_ERROR`
		* **[max_file_size=0]** `String|Number`  
		Maximum file size that the user can pick, in bytes. Optionally supports b, kb, mb, gb, tb suffixes. `e.g. "10mb" or "1gb"`. By default - not set. Dispatches `plupload.FILE_SIZE_ERROR`.
		* **[prevent_duplicates=false]** `Boolean`  
		Do not let duplicates into the queue. Dispatches `plupload.FILE_DUPLICATE_ERROR`.
	* **[flash_swf_url]** `String`  
	URL of the Flash swf.
	* **[headers]** `Object`  
	Custom headers to send with the upload. Hash of name/value pairs.
	* **[max_retries=0]** `Number`  
	How many times to retry the chunk or file, before triggering Error event.
	* **[multipart=true]** `Boolean`  
	Whether to send file and additional parameters as Multipart formated message.
	* **[multipart_params]** `Object`  
	Hash of key/value pairs to send with every file upload.
	* **[multi_selection=true]** `Boolean`  
	Enable ability to select multiple files at once in file dialog.
	* **[required_features]** `String|Object`  
	Either comma-separated list or hash of required features that chosen runtime should absolutely possess.
	* **[resize]** `Object`  
	Enable resizng of images on client-side. Applies to `image/jpeg` and `image/png` only. `e.g. {width : 200, height : 200, quality : 90, crop: true}`
		* **[width]** `Number`  
		If image is bigger, it will be resized.
		* **[height]** `Number`  
		If image is bigger, it will be resized.
		* **[quality=90]** `Number`  
		Compression quality for jpegs (1-100).
		* **[crop=false]** `Boolean`  
		Whether to crop images to exact dimensions. By default they will be resized proportionally.
	* **[runtimes="html5,flash,silverlight,html4"]** `String`  
	Comma separated list of runtimes, that Plupload will try in turn, moving to the next if previous fails.
	* **[silverlight_xap_url]** `String`  
	URL of the Silverlight xap.
	* **[unique_names=false]** `Boolean`  
	If true will generate unique filenames for uploaded files.
	* **[send_file_name=true]** `Boolean`  
	Whether to send file name as additional argument - 'name' (required for chunked uploads and some other cases where file name cannot be sent via normal ways).

<a name="properties" />
## Properties

<a name="id-property" />
### [id](/moxiecode/plupload/blob/master/src/plupload.js#L1658 "Defined at: src/plupload.js:1658") 

Unique id for the Uploader instance.

<a name="state-property" />
### [state](/moxiecode/plupload/blob/master/src/plupload.js#L1667 "Defined at: src/plupload.js:1667") 

Current state of the total uploading progress. This one can either be plupload.STARTED or plupload.STOPPED.
These states are controlled by the stop/start methods. The default value is STOPPED.

<a name="features-property" />
### [features](/moxiecode/plupload/blob/master/src/plupload.js#L1676 "Defined at: src/plupload.js:1676") 

Map of features that are available for the uploader runtime. Features will be filled
before the init event is called, these features can then be used to alter the UI for the end user.
Some of the current features that might be in this map is: dragdrop, chunks, jpgresize, pngresize.

<a name="runtime-property" />
### [runtime](/moxiecode/plupload/blob/master/src/plupload.js#L1686 "Defined at: src/plupload.js:1686") 

Current runtime name.

<a name="files-property" />
### [files](/moxiecode/plupload/blob/master/src/plupload.js#L1694 "Defined at: src/plupload.js:1694") 

Current upload queue, an array of File instances.

<a name="settings-property" />
### [settings](/moxiecode/plupload/blob/master/src/plupload.js#L1703 "Defined at: src/plupload.js:1703") 

Object with name/value settings.

<a name="total-property" />
### [total](/moxiecode/plupload/blob/master/src/plupload.js#L1711 "Defined at: src/plupload.js:1711") 

Total progess information. How many files has been uploaded, total percent etc.


<a name="methods" />
## Methods

<a name="init--method" />
### [init()](/moxiecode/plupload/blob/master/src/plupload.js#L1720 "Defined at: src/plupload.js:1720") 

Initializes the Uploader instance and adds internal event listeners.

<a name="setOption-optionvalue-method" />
### [setOption(option, [value])](/moxiecode/plupload/blob/master/src/plupload.js#L1769 "Defined at: src/plupload.js:1769") 

Set the value for the specified option(s).

__Arguments__

* **option** `String|Object`  
Name of the option to change or the set of key/value pairs
* **[value]** `Mixed`  
Value for the option (is ignored, if first argument is object)

<a name="getOption-option-method" />
### [getOption([option])](/moxiecode/plupload/blob/master/src/plupload.js#L1781 "Defined at: src/plupload.js:1781") 

Get the value for the specified option or the whole configuration, if not specified.

__Arguments__

* **[option]** `String`  
Name of the option to get

<a name="refresh--method" />
### [refresh()](/moxiecode/plupload/blob/master/src/plupload.js#L1796 "Defined at: src/plupload.js:1796") 

Refreshes the upload instance by dispatching out a refresh event to all runtimes.
This would for example reposition flash/silverlight shims on the page.

<a name="start--method" />
### [start()](/moxiecode/plupload/blob/master/src/plupload.js#L1811 "Defined at: src/plupload.js:1811") 

Starts uploading the queued files.

<a name="stop--method" />
### [stop()](/moxiecode/plupload/blob/master/src/plupload.js#L1825 "Defined at: src/plupload.js:1825") 

Stops the upload of the queued files.

<a name="disableBrowse-disable-method" />
### [disableBrowse(disable)](/moxiecode/plupload/blob/master/src/plupload.js#L1839 "Defined at: src/plupload.js:1839") 

Disables/enables browse button on request.

__Arguments__

* **disable** `Boolean`  
Whether to disable or enable (default: true)

<a name="getFile-id-method" />
### [getFile(id)](/moxiecode/plupload/blob/master/src/plupload.js#L1857 "Defined at: src/plupload.js:1857") 

Returns the specified file object by id.

__Arguments__

* **id** `String`  
File id to look for.

<a name="addFile-filefileName-method" />
### [addFile(file, [fileName])](/moxiecode/plupload/blob/master/src/plupload.js#L1873 "Defined at: src/plupload.js:1873") 

Adds file to the queue programmatically. Can be native file, instance of Plupload.File,
instance of mOxie.File, input[type="file"] element, or array of these. Fires FilesAdded, 
if any files were added to the queue. Otherwise nothing happens.

__Arguments__

* **file** `plupload.File|mOxie.File|File|Node|Array`  
File or files to add to the queue.
* **[fileName]** `String`  
If specified, will be used as a name for the file

<a name="removeFile-file-method" />
### [removeFile(file)](/moxiecode/plupload/blob/master/src/plupload.js#L1979 "Defined at: src/plupload.js:1979") 

Removes a specific file.

__Arguments__

* **file** `plupload.File|String`  
File to remove from queue.

<a name="splice-startlength-method" />
### [splice(start, length)](/moxiecode/plupload/blob/master/src/plupload.js#L1995 "Defined at: src/plupload.js:1995") 

Removes part of the queue and returns the files removed. This will also trigger the FilesRemoved and QueueChanged events.

__Arguments__

* **start** `Number`  
(Optional) Start index to remove from.
* **length** `Number`  
(Optional) Lengh of items to remove.

<a name="trigger-nameMultiple-method" />
### [trigger(name, Multiple)](/moxiecode/plupload/blob/master/src/plupload.js#L2036 "Defined at: src/plupload.js:2036") 

Dispatches the specified event name and its arguments to all listeners.

__Arguments__

* **name** `String`  
Event name to fire.
* **Multiple** `Object..`  
arguments to pass along to the listener functions.

<a name="hasEventListener-name-method" />
### [hasEventListener(name)](/moxiecode/plupload/blob/master/src/plupload.js#L2045 "Defined at: src/plupload.js:2045") 

Check whether uploader has any listeners to the specified event.

__Arguments__

* **name** `String`  
Event name to check for.

<a name="bind-namefuncscope-method" />
### [bind(name, func, scope)](/moxiecode/plupload/blob/master/src/plupload.js#L2053 "Defined at: src/plupload.js:2053") 

Adds an event listener by name.

__Arguments__

* **name** `String`  
Event name to listen for.
* **func** `Function`  
Function to call ones the event gets fired.
* **scope** `Object`  
Optional scope to execute the specified function in.

<a name="unbind-namefunc-method" />
### [unbind(name, func)](/moxiecode/plupload/blob/master/src/plupload.js#L2071 "Defined at: src/plupload.js:2071") 

Removes the specified event listener.

__Arguments__

* **name** `String`  
Name of event to remove.
* **func** `Function`  
Function to remove from listener.

<a name="unbindAll--method" />
### [unbindAll()](/moxiecode/plupload/blob/master/src/plupload.js#L2079 "Defined at: src/plupload.js:2079") 

Removes all event listeners.

<a name="destroy--method" />
### [destroy()](/moxiecode/plupload/blob/master/src/plupload.js#L2086 "Defined at: src/plupload.js:2086") 

Destroys Plupload instance and cleans after itself.


<a name="events" />
## Events
<a name="Init-event" />
### Init

Fires when the current RunTime has been initialized.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="PostInit-event" />
### PostInit

Fires after the init event incase you need to perform actions there.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="OptionChanged-event" />
### OptionChanged

Fires when the option is changed in via uploader.setOption().

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **name** `String`  
Name of the option that was changed
* **value** `Mixed`  
New value for the specified option
* **oldValue** `Mixed`  
Previous value of the option

<a name="Refresh-event" />
### Refresh

Fires when the silverlight/flash or other shim needs to move.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="StateChanged-event" />
### StateChanged

Fires when the overall state is being changed for the upload queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="Browse-event" />
### Browse

Fires when browse_button is clicked and browse dialog shows.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="FileFiltered-event" />
### FileFiltered

Fires for every filtered file before it is added to the queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
Another file that has to be added to the queue.

<a name="QueueChanged-event" />
### QueueChanged

Fires when the file queue is changed. In other words when files are added/removed to the files array of the uploader instance.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="FilesAdded-event" />
### FilesAdded

Fires after files were filtered and added to the queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **files** `Array`  
Array of file objects that were added to queue by the user.

<a name="FilesRemoved-event" />
### FilesRemoved

Fires when file is removed from the queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **files** `Array`  
Array of files that got removed.

<a name="BeforeUpload-event" />
### BeforeUpload

Fires just before a file is uploaded. Can be used to cancel the upload for the specified file
by returning false from the handler.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File to be uploaded.

<a name="UploadFile-event" />
### UploadFile

Fires when a file is to be uploaded by the runtime.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File to be uploaded.

<a name="UploadProgress-event" />
### UploadProgress

Fires while a file is being uploaded. Use this event to update the current file upload progress.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File that is currently being uploaded.

<a name="ChunkUploaded-event" />
### ChunkUploaded

Fires when file chunk is uploaded.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File that the chunk was uploaded for.
* **result** `Object`  
Object with response properties.
	* **offset** `Number`  
	The amount of bytes the server has received so far, including this chunk.
	* **total** `Number`  
	The size of the file.
	* **response** `String`  
	The response body sent by the server.
	* **status** `Number`  
	The HTTP status code sent by the server.
	* **responseHeaders** `String`  
	All the response headers as a single string.

<a name="FileUploaded-event" />
### FileUploaded

Fires when a file is successfully uploaded.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File that was uploaded.
* **result** `Object`  
Object with response properties.
	* **response** `String`  
	The response body sent by the server.
	* **status** `Number`  
	The HTTP status code sent by the server.
	* **responseHeaders** `String`  
	All the response headers as a single string.

<a name="UploadComplete-event" />
### UploadComplete

Fires when all files in a queue are uploaded.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **files** `Array`  
Array of file objects that was added to queue/selected by the user.

<a name="Error-event" />
### Error

Fires when a error occurs.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **error** `Object`  
Contains code, message and sometimes file and other details.
	* **code** `Number`  
	The plupload error code.
	* **message** `String`  
	Description of the error (uses i18n).

<a name="Destroy-event" />
### Destroy

Fires when destroy method is called.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.


