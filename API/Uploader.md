# Uploader
_Defined at: [src/plupload.js:451](/moxiecode/plupload/blob/master/src/plupload.js#L451)_


undefined

## Properties

* [id](#id)
* [state](#state)
* [features](#features)
* [files](#files)
* [settings](#settings)
* [total](#total)

## Methods

* [init](#init)
* [refresh](#refresh)
* [start](#start)
* [stop](#stop)
* [disableBrowse](#disableBrowse)
* [getFile](#getFile)
* [removeFile](#removeFile)
* [splice](#splice)
* [trigger](#trigger)
* [hasEventListener](#hasEventListener)
* [bind](#bind)
* [unbind](#unbind)
* [unbindAll](#unbindAll)
* [destroy](#destroy)

## Events

* [Init](#Init)
* [PostInit](#PostInit)
* [Refresh](#Refresh)
* [StateChanged](#StateChanged)
* [UploadFile](#UploadFile)
* [BeforeUpload](#BeforeUpload)
* [QueueChanged](#QueueChanged)
* [UploadProgress](#UploadProgress)
* [FilesRemoved](#FilesRemoved)
* [FilesAdded](#FilesAdded)
* [FileUploaded](#FileUploaded)
* [ChunkUploaded](#ChunkUploaded)
* [UploadComplete](#UploadComplete)
* [Error](#Error)
* [Destroy](#Destroy)

## Properties

<a name="id" />
### id
_Defined at: [src/plupload.js:764](/moxiecode/plupload/blob/master/src/plupload.js#L764)_


Unique id for the Uploader instance.

---------------------------------------

<a name="state" />
### state
_Defined at: [src/plupload.js:772](/moxiecode/plupload/blob/master/src/plupload.js#L772)_


Current state of the total uploading progress. This one can either be plupload.STARTED or plupload.STOPPED.
These states are controlled by the stop/start methods. The default value is STOPPED.

---------------------------------------

<a name="features" />
### features
_Defined at: [src/plupload.js:782](/moxiecode/plupload/blob/master/src/plupload.js#L782)_


Map of features that are available for the uploader runtime. Features will be filled
before the init event is called, these features can then be used to alter the UI for the end user.
Some of the current features that might be in this map is: dragdrop, chunks, jpgresize, pngresize.

---------------------------------------

<a name="files" />
### files
_Defined at: [src/plupload.js:792](/moxiecode/plupload/blob/master/src/plupload.js#L792)_


Current upload queue, an array of File instances.

---------------------------------------

<a name="settings" />
### settings
_Defined at: [src/plupload.js:801](/moxiecode/plupload/blob/master/src/plupload.js#L801)_


Object with name/value settings.

---------------------------------------

<a name="total" />
### total
_Defined at: [src/plupload.js:809](/moxiecode/plupload/blob/master/src/plupload.js#L809)_


Total progess information. How many files has been uploaded, total percent etc.

---------------------------------------


## Methods

<a name="init" />
### init
_Defined at: [src/plupload.js:818](/moxiecode/plupload/blob/master/src/plupload.js#L818)_


Initializes the Uploader instance and adds internal event listeners.

---------------------------------------

<a name="refresh" />
### refresh
_Defined at: [src/plupload.js:1144](/moxiecode/plupload/blob/master/src/plupload.js#L1144)_


Refreshes the upload instance by dispatching out a refresh event to all runtimes.
This would for example reposition flash/silverlight shims on the page.

---------------------------------------

<a name="start" />
### start
_Defined at: [src/plupload.js:1155](/moxiecode/plupload/blob/master/src/plupload.js#L1155)_


Starts uploading the queued files.

---------------------------------------

<a name="stop" />
### stop
_Defined at: [src/plupload.js:1169](/moxiecode/plupload/blob/master/src/plupload.js#L1169)_


Stops the upload of the queued files.

---------------------------------------

<a name="disableBrowse" />
### disableBrowse(disable)
_Defined at: [src/plupload.js:1182](/moxiecode/plupload/blob/master/src/plupload.js#L1182)_


Disables/enables browse button on request.

__Arguments__

* **disable** _(Boolean)_ Whether to disable or enable (default: true)

---------------------------------------

<a name="getFile" />
### getFile(id)
_Defined at: [src/plupload.js:1198](/moxiecode/plupload/blob/master/src/plupload.js#L1198)_


Returns the specified file object by id.

__Arguments__

* **id** _(String)_ File id to look for.

---------------------------------------

<a name="removeFile" />
### removeFile(file)
_Defined at: [src/plupload.js:1215](/moxiecode/plupload/blob/master/src/plupload.js#L1215)_


Removes a specific file.

__Arguments__

* **file** _(plupload.File)_ File to remove from queue.

---------------------------------------

<a name="splice" />
### splice(start, length)
_Defined at: [src/plupload.js:1231](/moxiecode/plupload/blob/master/src/plupload.js#L1231)_


Removes part of the queue and returns the files removed. This will also trigger the FilesRemoved and QueueChanged events.

__Arguments__

* **start** _(Number)_ (Optional) Start index to remove from.
* **length** _(Number)_ (Optional) Lengh of items to remove.

---------------------------------------

<a name="trigger" />
### trigger(name, Multiple)
_Defined at: [src/plupload.js:1251](/moxiecode/plupload/blob/master/src/plupload.js#L1251)_


Dispatches the specified event name and it's arguments to all listeners.

__Arguments__

* **name** _(String)_ Event name to fire.
* **Multiple** _(Object..)_ arguments to pass along to the listener functions.

---------------------------------------

<a name="hasEventListener" />
### hasEventListener(name)
_Defined at: [src/plupload.js:1281](/moxiecode/plupload/blob/master/src/plupload.js#L1281)_


Check whether uploader has any listeners to the specified event.

__Arguments__

* **name** _(String)_ Event name to check for.

---------------------------------------

<a name="bind" />
### bind(name, func, scope)
_Defined at: [src/plupload.js:1291](/moxiecode/plupload/blob/master/src/plupload.js#L1291)_


Adds an event listener by name.

__Arguments__

* **name** _(String)_ Event name to listen for.
* **func** _(Function)_ Function to call ones the event gets fired.
* **scope** _(Object)_ Optional scope to execute the specified function in.

---------------------------------------

<a name="unbind" />
### unbind(name, func)
_Defined at: [src/plupload.js:1308](/moxiecode/plupload/blob/master/src/plupload.js#L1308)_


Removes the specified event listener.

__Arguments__

* **name** _(String)_ Name of event to remove.
* **func** _(Function)_ Function to remove from listener.

---------------------------------------

<a name="unbindAll" />
### unbindAll
_Defined at: [src/plupload.js:1339](/moxiecode/plupload/blob/master/src/plupload.js#L1339)_


Removes all event listeners.

---------------------------------------

<a name="destroy" />
### destroy
_Defined at: [src/plupload.js:1352](/moxiecode/plupload/blob/master/src/plupload.js#L1352)_


Destroys Plupload instance and cleans after itself.

---------------------------------------


## Events

<a name="Init" />
### Init
_Defined at: [src/plupload.js:1365](/moxiecode/plupload/blob/master/src/plupload.js#L1365)_


Fires when the current RunTime has been initialized.

---------------------------------------

<a name="PostInit" />
### PostInit
_Defined at: [src/plupload.js:1372](/moxiecode/plupload/blob/master/src/plupload.js#L1372)_


Fires after the init event incase you need to perform actions there.

---------------------------------------

<a name="Refresh" />
### Refresh
_Defined at: [src/plupload.js:1379](/moxiecode/plupload/blob/master/src/plupload.js#L1379)_


Fires when the silverlight/flash or other shim needs to move.

---------------------------------------

<a name="StateChanged" />
### StateChanged
_Defined at: [src/plupload.js:1386](/moxiecode/plupload/blob/master/src/plupload.js#L1386)_


Fires when the overall state is being changed for the upload queue.

---------------------------------------

<a name="UploadFile" />
### UploadFile
_Defined at: [src/plupload.js:1393](/moxiecode/plupload/blob/master/src/plupload.js#L1393)_


Fires when a file is to be uploaded by the runtime.

---------------------------------------

<a name="BeforeUpload" />
### BeforeUpload
_Defined at: [src/plupload.js:1401](/moxiecode/plupload/blob/master/src/plupload.js#L1401)_


Fires when just before a file is uploaded. This event enables you to override settings
on the uploader instance before the file is uploaded.

---------------------------------------

<a name="QueueChanged" />
### QueueChanged
_Defined at: [src/plupload.js:1410](/moxiecode/plupload/blob/master/src/plupload.js#L1410)_


Fires when the file queue is changed. In other words when files are added/removed to the files array of the uploader instance.

---------------------------------------

<a name="UploadProgress" />
### UploadProgress
_Defined at: [src/plupload.js:1417](/moxiecode/plupload/blob/master/src/plupload.js#L1417)_


Fires while a file is being uploaded. Use this event to update the current file upload progress.

---------------------------------------

<a name="FilesRemoved" />
### FilesRemoved
_Defined at: [src/plupload.js:1425](/moxiecode/plupload/blob/master/src/plupload.js#L1425)_


Fires while a file was removed from queue.

---------------------------------------

<a name="FilesAdded" />
### FilesAdded
_Defined at: [src/plupload.js:1433](/moxiecode/plupload/blob/master/src/plupload.js#L1433)_


Fires while when the user selects files to upload.

---------------------------------------

<a name="FileUploaded" />
### FileUploaded
_Defined at: [src/plupload.js:1441](/moxiecode/plupload/blob/master/src/plupload.js#L1441)_


Fires when a file is successfully uploaded.

---------------------------------------

<a name="ChunkUploaded" />
### ChunkUploaded
_Defined at: [src/plupload.js:1450](/moxiecode/plupload/blob/master/src/plupload.js#L1450)_


Fires when file chunk is uploaded.

---------------------------------------

<a name="UploadComplete" />
### UploadComplete
_Defined at: [src/plupload.js:1459](/moxiecode/plupload/blob/master/src/plupload.js#L1459)_


Fires when all files in a queue are uploaded.

---------------------------------------

<a name="Error" />
### Error
_Defined at: [src/plupload.js:1467](/moxiecode/plupload/blob/master/src/plupload.js#L1467)_


Fires when a error occurs.

---------------------------------------

<a name="Destroy" />
### Destroy
_Defined at: [src/plupload.js:1475](/moxiecode/plupload/blob/master/src/plupload.js#L1475)_


Fires when destroy method is called.

---------------------------------------


