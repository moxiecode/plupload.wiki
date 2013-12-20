### Table of Contents
* [Constructor](#Plupload-method)
* [Properties](#properties)
	* [VERSION](#VERSION-property) `static`
	* [STOPPED](#STOPPED-property) `static`
	* [STARTED](#STARTED-property) `static`
	* [QUEUED](#QUEUED-property) `static`
	* [UPLOADING](#UPLOADING-property) `static`
	* [FAILED](#FAILED-property) `static`
	* [DONE](#DONE-property) `static`
	* [GENERIC_ERROR](#GENERIC_ERROR-property) `static`
	* [HTTP_ERROR](#HTTP_ERROR-property) `static`
	* [IO_ERROR](#IO_ERROR-property) `static`
	* [SECURITY_ERROR](#SECURITY_ERROR-property) `static`
	* [INIT_ERROR](#INIT_ERROR-property) `static`
	* [FILE_SIZE_ERROR](#FILE_SIZE_ERROR-property) `static`
	* [FILE_EXTENSION_ERROR](#FILE_EXTENSION_ERROR-property) `static`
	* [FILE_DUPLICATE_ERROR](#FILE_DUPLICATE_ERROR-property) `static`
	* [IMAGE_FORMAT_ERROR](#IMAGE_FORMAT_ERROR-property) `static`
	* [IMAGE_MEMORY_ERROR](#IMAGE_MEMORY_ERROR-property) `static`
	* [IMAGE_DIMENSIONS_ERROR](#IMAGE_DIMENSIONS_ERROR-property) `static`
	* [mimeTypes](#mimeTypes-property) 
* [Methods](#methods)
	* [typeOf(o)](#typeOf-o-method) `static`
	* [extend(target, obj)](#extend-targetobj-method) `static`
	* [guid()](#guid--method) `static`

<a name="properties" />
## Properties

<a name="VERSION-property" />
### [VERSION](/moxiecode/plupload/blob/master/src/plupload.js#L81 "Defined at: src/plupload.js:81") `static`

Plupload version will be replaced on build.

<a name="STOPPED-property" />
### [STOPPED](/moxiecode/plupload/blob/master/src/plupload.js#L91 "Defined at: src/plupload.js:91") `static`

Inital state of the queue and also the state ones it's finished all it's uploads.

<a name="STARTED-property" />
### [STARTED](/moxiecode/plupload/blob/master/src/plupload.js#L100 "Defined at: src/plupload.js:100") `static`

Upload process is running

<a name="QUEUED-property" />
### [QUEUED](/moxiecode/plupload/blob/master/src/plupload.js#L109 "Defined at: src/plupload.js:109") `static`

File is queued for upload

<a name="UPLOADING-property" />
### [UPLOADING](/moxiecode/plupload/blob/master/src/plupload.js#L118 "Defined at: src/plupload.js:118") `static`

File is being uploaded

<a name="FAILED-property" />
### [FAILED](/moxiecode/plupload/blob/master/src/plupload.js#L127 "Defined at: src/plupload.js:127") `static`

File has failed to be uploaded

<a name="DONE-property" />
### [DONE](/moxiecode/plupload/blob/master/src/plupload.js#L136 "Defined at: src/plupload.js:136") `static`

File has been uploaded successfully

<a name="GENERIC_ERROR-property" />
### [GENERIC_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L147 "Defined at: src/plupload.js:147") `static`

Generic error for example if an exception is thrown inside Silverlight.

<a name="HTTP_ERROR-property" />
### [HTTP_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L156 "Defined at: src/plupload.js:156") `static`

HTTP transport error. For example if the server produces a HTTP status other than 200.

<a name="IO_ERROR-property" />
### [IO_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L165 "Defined at: src/plupload.js:165") `static`

Generic I/O error. For exampe if it wasn't possible to open the file stream on local machine.

<a name="SECURITY_ERROR-property" />
### [SECURITY_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L174 "Defined at: src/plupload.js:174") `static`

Generic I/O error. For exampe if it wasn't possible to open the file stream on local machine.

<a name="INIT_ERROR-property" />
### [INIT_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L183 "Defined at: src/plupload.js:183") `static`

Initialization error. Will be triggered if no runtime was initialized.

<a name="FILE_SIZE_ERROR-property" />
### [FILE_SIZE_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L192 "Defined at: src/plupload.js:192") `static`

File size error. If the user selects a file that is too large it will be blocked and an error of this type will be triggered.

<a name="FILE_EXTENSION_ERROR-property" />
### [FILE_EXTENSION_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L201 "Defined at: src/plupload.js:201") `static`

File extension error. If the user selects a file that isn't valid according to the filters setting.

<a name="FILE_DUPLICATE_ERROR-property" />
### [FILE_DUPLICATE_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L210 "Defined at: src/plupload.js:210") `static`

Duplicate file error. If prevent_duplicates is set to true and user selects the same file again.

<a name="IMAGE_FORMAT_ERROR-property" />
### [IMAGE_FORMAT_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L219 "Defined at: src/plupload.js:219") `static`

Runtime will try to detect if image is proper one. Otherwise will throw this error.

<a name="IMAGE_MEMORY_ERROR-property" />
### [IMAGE_MEMORY_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L228 "Defined at: src/plupload.js:228") `static`

While working on the image runtime will try to detect if the operation may potentially run out of memeory and will throw this error.

<a name="IMAGE_DIMENSIONS_ERROR-property" />
### [IMAGE_DIMENSIONS_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L237 "Defined at: src/plupload.js:237") `static`

Each runtime has an upper limit on a dimension of the image it can handle. If bigger, will throw this error.

<a name="mimeTypes-property" />
### [mimeTypes](/moxiecode/plupload/blob/master/src/plupload.js#L246 "Defined at: src/plupload.js:246") 

Mime type lookup table.


<a name="methods" />
## Methods

<a name="typeOf-o-method" />
### [typeOf(o)](/moxiecode/plupload/blob/master/src/plupload.js#L260 "Defined at: src/plupload.js:260") `static`

Gets the true type of the built-in object (better version of typeof).

__Arguments__

* **o** `Object`  
Object to check.

<a name="extend-targetobj-method" />
### [extend(target, obj)](/moxiecode/plupload/blob/master/src/plupload.js#L271 "Defined at: src/plupload.js:271") `static`

Extends the specified object with another object.

__Arguments__

* **target** `Object`  
Object to extend.
* **obj** `Object..`  
Multiple objects to extend with.

<a name="guid--method" />
### [guid()](/moxiecode/plupload/blob/master/src/plupload.js#L282 "Defined at: src/plupload.js:282") `static`

Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact milisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an ansteriod. You can also if you want to be 100% sure set the plupload.guidPrefix property
to an user unique key.


