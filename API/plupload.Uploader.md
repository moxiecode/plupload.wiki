_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [id](#id-property)  
	* [state](#state-property)  
	* [features](#features-property)  *(depricated)*
	* [settings](#settings-property)  *(depricated: Use &#x60;getOption()/setOption()&#x60;)*
	* [runtime](#runtime-property)  *(depricated: There might be multiple runtimes per uploader)*
	* [files](#files-property)  *(depricated: use forEachItem(callback) to cycle over the items in the queue)*
	* [total](#total-property)  *(depricated: use stats)*
* [Methods](#methods)
	* [init()](#init-method)  
	* [setOption(option, [value])](#setOption-method-optionvalue)  
	* [refresh()](#refresh-method)  
	* [stop()](#stop-method)  
	* [disableBrowse(disable)](#disableBrowse-method-disable)  
	* [getFile(id)](#getFile-method-id)  *(depricated: use getItem())*
	* [addFile(file, [fileName])](#addFile-method-filefileName)  
	* [removeFile(file)](#removeFile-method-file)  
	* [splice(start, length)](#splice-method-startlength)  
	* [trigger(name, Multiple)](#trigger-method-nameMultiple)  
	* [hasEventListener(name)](#hasEventListener-method-name)  
	* [bind(name, fn, [scope], [priority=0])](#bind-method-namefnscopepriority0)  
	* [unbind(name, fn)](#unbind-method-namefn)  
	* [unbindAll()](#unbindAll-method)  
	* [addFileFilter(name, cb)](#addFileFilter-method-namecb) `static` 
	* [predictRuntime(config, [runtimes])](#predictRuntime-method-configruntimes) `static` 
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
	* [CancelUpload](#CancelUpload-event) 
	* [Error](#Error-event) 
	* [Destroy](#Destroy-event) 

## Constructor
<a name="Constructor-method" />
### [plupload.Uploader(settings, options.width, [options.height=width], [options.type='image/jpeg'], [options.quality=90], [options.crop='cc'], [options.fit=true], [options.preserveHeaders=true], [options.resample='default'], [options.multipass=true])](/moxiecode/plupload/blob/master/src/Uploader.js#L12 "Defined at: src/Uploader.js:12") 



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
	* **[params]** `Object`  
	Hash of key/value pairs to send with every file upload.
	* **[http_method="POST"]** `String`  
	HTTP method to use during upload (only PUT or POST allowed).
	* **[multi_selection=true]** `Boolean`  
	Enable ability to select multiple files at once in file dialog.
	* **[required_features]** `String|Object`  
	Either comma-separated list or hash of required features that chosen runtime should absolutely possess.
	* **[resize]** `Object`  
	Enable resizing of images on client-side. Applies to `image/jpeg` and `image/png` only. `e.g. {width : 200, height : 200, quality : 90, crop: true}`
	* **[runtimes="html5,flash,silverlight,html4"]** `String`  
	Comma separated list of runtimes, that Plupload will try in turn, moving to the next if previous fails.
	* **[silverlight_xap_url]** `String`  
	URL of the Silverlight xap.
	* **[unique_names=false]** `Boolean`  
	If true will generate unique filenames for uploaded files.
	* **[send_file_name=true]** `Boolean`  
	Whether to send file name as additional argument - 'name' (required for chunked uploads and some other cases where file name cannot be sent via normal ways).
* **options.width** `Number`  
Resulting width
* **[options.height=width]** `Number`  
Resulting height (optional, if not supplied will default to width)
* **[options.type='image/jpeg']** `String`  
MIME type of the resulting image
* **[options.quality=90]** `Number`  
In the case of JPEG, controls the quality of resulting image
* **[options.crop='cc']** `Boolean`  
If not falsy, image will be cropped, by default from center
* **[options.fit=true]** `Boolean`  
In case of crop whether to upscale the image to fit the exact dimensions
* **[options.preserveHeaders=true]** `Boolean`  
Whether to preserve meta headers (on JPEGs after resize)
* **[options.resample='default']** `String`  
Resampling algorithm to use during resize
* **[options.multipass=true]** `Boolean`  
Whether to scale the image in steps (results in better quality)

<a name="properties" />
## Properties

<a name="id-property" />
### [id](/moxiecode/plupload/blob/master/src/Uploader.js#L287 "Defined at: src/Uploader.js:287") 

##### Unique id for the Uploader instance.

<a name="state-property" />
### [state](/moxiecode/plupload/blob/master/src/Uploader.js#L296 "Defined at: src/Uploader.js:296") 

##### Current state of the total uploading progress. This one can either be plupload.STARTED or plupload.STOPPED.
These states are controlled by the stop/start methods. The default value is STOPPED.

<a name="features-property" />
### [features](/moxiecode/plupload/blob/master/src/Uploader.js#L305 "Defined at: src/Uploader.js:305") 

##### *(depricated)*Map of features that are available for the uploader runtime. Features will be filled
before the init event is called, these features can then be used to alter the UI for the end user.
Some of the current features that might be in this map is: dragdrop, chunks, jpgresize, pngresize.

<a name="settings-property" />
### [settings](/moxiecode/plupload/blob/master/src/Uploader.js#L316 "Defined at: src/Uploader.js:316") 

##### *(depricated: Use &#x60;getOption()/setOption()&#x60;)*Object with name/value settings.

<a name="runtime-property" />
### [runtime](/moxiecode/plupload/blob/master/src/Uploader.js#L325 "Defined at: src/Uploader.js:325") 

##### *(depricated: There might be multiple runtimes per uploader)*Current runtime name

<a name="files-property" />
### [files](/moxiecode/plupload/blob/master/src/Uploader.js#L334 "Defined at: src/Uploader.js:334") 

##### *(depricated: use forEachItem(callback) to cycle over the items in the queue)*Current upload queue, an array of File instances

<a name="total-property" />
### [total](/moxiecode/plupload/blob/master/src/Uploader.js#L343 "Defined at: src/Uploader.js:343") 

##### *(depricated: use stats)*Total progess information. How many files has been uploaded, total percent etc.


<a name="methods" />
## Methods

<a name="init-method" />
### [init()](/moxiecode/plupload/blob/master/src/Uploader.js#L351 "Defined at: src/Uploader.js:351") 

##### Initializes the Uploader instance and adds internal event listeners.

<a name="setOption-method-optionvalue" />
### [setOption(option, [value])](/moxiecode/plupload/blob/master/src/Uploader.js#L429 "Defined at: src/Uploader.js:429") 

##### Set the value for the specified option(s).

__Arguments__

* **option** `String|Object`  
Name of the option to change or the set of key/value pairs
* **[value]** `Mixed`  
Value for the option (is ignored, if first argument is object)

<a name="refresh-method" />
### [refresh()](/moxiecode/plupload/blob/master/src/Uploader.js#L472 "Defined at: src/Uploader.js:472") 

##### Refreshes the upload instance by dispatching out a refresh event to all runtimes.
This would for example reposition flash/silverlight shims on the page.

<a name="stop-method" />
### [stop()](/moxiecode/plupload/blob/master/src/Uploader.js#L494 "Defined at: src/Uploader.js:494") 

##### Stops the upload of the queued files.

<a name="disableBrowse-method-disable" />
### [disableBrowse(disable)](/moxiecode/plupload/blob/master/src/Uploader.js#L508 "Defined at: src/Uploader.js:508") 

##### Disables/enables browse button on request.

__Arguments__

* **disable** `Boolean`  
Whether to disable or enable (default: true)

<a name="getFile-method-id" />
### [getFile(id)](/moxiecode/plupload/blob/master/src/Uploader.js#L526 "Defined at: src/Uploader.js:526") 

##### *(depricated: use getItem())*Returns the specified FileUploader object by id

__Arguments__

* **id** `String`  
FileUploader id to look for

<a name="addFile-method-filefileName" />
### [addFile(file, [fileName])](/moxiecode/plupload/blob/master/src/Uploader.js#L538 "Defined at: src/Uploader.js:538") 

##### Adds file to the queue programmatically. Can be native file, instance of Plupload.File,
instance of mOxie.File, input[type="file"] element, or array of these. Fires FilesAdded, 
if any files were added to the queue. Otherwise nothing happens.

__Arguments__

* **file** `plupload.File|mOxie.File|File|Node|Array`  
File or files to add to the queue.
* **[fileName]** `String`  
If specified, will be used as a name for the file

<a name="removeFile-method-file" />
### [removeFile(file)](/moxiecode/plupload/blob/master/src/Uploader.js#L672 "Defined at: src/Uploader.js:672") 

##### Removes a specific item from the queue

__Arguments__

* **file** `plupload.FileUploader|String`  


<a name="splice-method-startlength" />
### [splice(start, length)](/moxiecode/plupload/blob/master/src/Uploader.js#L686 "Defined at: src/Uploader.js:686") 

##### Removes part of the queue and returns removed files.
Triggers FilesRemoved and consequently QueueChanged events.

__Arguments__

* **start** `Number`  
(Optional) Start index to remove from
* **length** `Number`  
(Optional) Length of items to remove

<a name="trigger-method-nameMultiple" />
### [trigger(name, Multiple)](/moxiecode/plupload/blob/master/src/Uploader.js#L733 "Defined at: src/Uploader.js:733") 

##### Dispatches the specified event name and its arguments to all listeners.

__Arguments__

* **name** `String`  
Event name to fire.
* **Multiple** `Object..`  
arguments to pass along to the listener functions.

<a name="hasEventListener-method-name" />
### [hasEventListener(name)](/moxiecode/plupload/blob/master/src/Uploader.js#L770 "Defined at: src/Uploader.js:770") 

##### Check whether uploader has any listeners to the specified event.

__Arguments__

* **name** `String`  
Event name to check for.

<a name="bind-method-namefnscopepriority0" />
### [bind(name, fn, [scope], [priority=0])](/moxiecode/plupload/blob/master/src/Uploader.js#L778 "Defined at: src/Uploader.js:778") 

##### Adds an event listener by name.

__Arguments__

* **name** `String`  
Event name to listen for.
* **fn** `Function`  
Function to call ones the event gets fired.
* **[scope]** `Object`  
Optional scope to execute the specified function in.
* **[priority=0]** `Number`  
Priority of the event handler - handlers with higher priorities will be called first

<a name="unbind-method-namefn" />
### [unbind(name, fn)](/moxiecode/plupload/blob/master/src/Uploader.js#L792 "Defined at: src/Uploader.js:792") 

##### Removes the specified event listener.

__Arguments__

* **name** `String`  
Name of event to remove.
* **fn** `Function`  
Function to remove from listener.

<a name="unbindAll-method" />
### [unbindAll()](/moxiecode/plupload/blob/master/src/Uploader.js#L800 "Defined at: src/Uploader.js:800") 

##### Removes all event listeners.

<a name="addFileFilter-method-namecb" />
### [addFileFilter(name, cb)](/moxiecode/plupload/blob/master/src/Uploader.js#L1215 "Defined at: src/Uploader.js:1215") `static`

##### Registers a filter that will be executed for each file added to the queue.
If callback returns false, file will not be added.

Callback receives two arguments: a value for the filter as it was specified in settings.filters
and a file to be filtered. Callback is executed in the context of uploader instance.

__Arguments__

* **name** `String`  
Name of the filter by which it can be referenced in settings.filters
* **cb** `String`  
Callback - the actual routine that every added file must pass

<a name="predictRuntime-method-configruntimes" />
### [predictRuntime(config, [runtimes])](/moxiecode/plupload/blob/master/src/Uploader.js#L1232 "Defined at: src/Uploader.js:1232") `static`

##### A way to predict what runtime will be choosen in the current environment with the
specified settings.

__Arguments__

* **config** `Object|String`  
Plupload settings to check
* **[runtimes]** `String`  
Comma-separated list of runtimes to check against


<a name="events" />
## Events
<a name="Init-event" />
### Init

##### Fires when the current RunTime has been initialized.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="PostInit-event" />
### PostInit

##### Fires after the init event incase you need to perform actions there.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="OptionChanged-event" />
### OptionChanged

##### Fires when the option is changed in via uploader.setOption().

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

##### Fires when the silverlight/flash or other shim needs to move.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="StateChanged-event" />
### StateChanged

##### Fires when the overall state is being changed for the upload queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="Browse-event" />
### Browse

##### Fires when browse_button is clicked and browse dialog shows.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="FileFiltered-event" />
### FileFiltered

##### Fires for every filtered file before it is added to the queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
Another file that has to be added to the queue.

<a name="QueueChanged-event" />
### QueueChanged

##### Fires when the file queue is changed. In other words when files are added/removed to the files array of the uploader instance.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="FilesAdded-event" />
### FilesAdded

##### Fires after files were filtered and added to the queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **files** `Array`  
Array of FileUploader objects that were added to the queue by user.

<a name="FilesRemoved-event" />
### FilesRemoved

##### Fires when file is removed from the queue.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **files** `Array`  
Array of files that got removed.

<a name="BeforeUpload-event" />
### BeforeUpload

##### Fires just before a file is uploaded. Can be used to cancel upload of the current file
by returning false from the handler.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File to be uploaded.

<a name="UploadFile-event" />
### UploadFile

##### Fires when a file is to be uploaded by the runtime.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File to be uploaded.

<a name="UploadProgress-event" />
### UploadProgress

##### Fires while a file is being uploaded. Use this event to update the current file upload progress.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.
* **file** `plupload.File`  
File that is currently being uploaded.

<a name="ChunkUploaded-event" />
### ChunkUploaded

##### Fires when file chunk is uploaded.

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

##### Fires when a file is successfully uploaded.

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

##### Fires when all files in a queue are uploaded

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="CancelUpload-event" />
### CancelUpload

##### Fires whenever upload is aborted for some reason

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.

<a name="Error-event" />
### Error

##### Fires when a error occurs.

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

##### Fires when destroy method is called.

__Arguments__

* **uploader** `plupload.Uploader`  
Uploader instance sending the event.


