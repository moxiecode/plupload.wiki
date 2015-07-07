_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)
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
	* [MEMORY_ERROR](#MEMORY_ERROR-property) `static`
	* [IMAGE_DIMENSIONS_ERROR](#IMAGE_DIMENSIONS_ERROR-property) `static`
	* [mimeTypes](#mimeTypes-property) 
* [Methods](#methods)
	* [typeOf(o)](#typeOf-method-o) `static`
	* [extend(target, obj)](#extend-method-targetobj) `static`
	* [guid()](#guid-method) `static`

<a name="properties" />
## Properties

<a name="VERSION-property" />
### [VERSION](/moxiecode/plupload/blob/master/src/plupload.js#L77 "Defined at: src/plupload.js:77") `static`

Plupload version will be replaced on build.

<a name="STOPPED-property" />
### [STOPPED](/moxiecode/plupload/blob/master/src/plupload.js#L87 "Defined at: src/plupload.js:87") `static`

The state of the queue before it has started and after it has finished

<a name="STARTED-property" />
### [STARTED](/moxiecode/plupload/blob/master/src/plupload.js#L96 "Defined at: src/plupload.js:96") `static`

Upload process is running

<a name="QUEUED-property" />
### [QUEUED](/moxiecode/plupload/blob/master/src/plupload.js#L105 "Defined at: src/plupload.js:105") `static`

File is queued for upload

<a name="UPLOADING-property" />
### [UPLOADING](/moxiecode/plupload/blob/master/src/plupload.js#L114 "Defined at: src/plupload.js:114") `static`

File is being uploaded

<a name="FAILED-property" />
### [FAILED](/moxiecode/plupload/blob/master/src/plupload.js#L123 "Defined at: src/plupload.js:123") `static`

File has failed to be uploaded

<a name="DONE-property" />
### [DONE](/moxiecode/plupload/blob/master/src/plupload.js#L132 "Defined at: src/plupload.js:132") `static`

File has been uploaded successfully

<a name="GENERIC_ERROR-property" />
### [GENERIC_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L143 "Defined at: src/plupload.js:143") `static`

Generic error for example if an exception is thrown inside Silverlight.

<a name="HTTP_ERROR-property" />
### [HTTP_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L152 "Defined at: src/plupload.js:152") `static`

HTTP transport error. For example if the server produces a HTTP status other than 200.

<a name="IO_ERROR-property" />
### [IO_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L161 "Defined at: src/plupload.js:161") `static`

Generic I/O error. For example if it wasn't possible to open the file stream on local machine.

<a name="SECURITY_ERROR-property" />
### [SECURITY_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L170 "Defined at: src/plupload.js:170") `static`



<a name="INIT_ERROR-property" />
### [INIT_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L177 "Defined at: src/plupload.js:177") `static`

Initialization error. Will be triggered if no runtime was initialized.

<a name="FILE_SIZE_ERROR-property" />
### [FILE_SIZE_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L186 "Defined at: src/plupload.js:186") `static`

File size error. If the user selects a file that is too large it will be blocked and an error of this type will be triggered.

<a name="FILE_EXTENSION_ERROR-property" />
### [FILE_EXTENSION_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L195 "Defined at: src/plupload.js:195") `static`

File extension error. If the user selects a file that isn't valid according to the filters setting.

<a name="FILE_DUPLICATE_ERROR-property" />
### [FILE_DUPLICATE_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L204 "Defined at: src/plupload.js:204") `static`

Duplicate file error. If prevent_duplicates is set to true and user selects the same file again.

<a name="IMAGE_FORMAT_ERROR-property" />
### [IMAGE_FORMAT_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L213 "Defined at: src/plupload.js:213") `static`

Runtime will try to detect if image is proper one. Otherwise will throw this error.

<a name="MEMORY_ERROR-property" />
### [MEMORY_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L222 "Defined at: src/plupload.js:222") `static`

While working on files runtime may run out of memory and will throw this error.

<a name="IMAGE_DIMENSIONS_ERROR-property" />
### [IMAGE_DIMENSIONS_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L232 "Defined at: src/plupload.js:232") `static`

Each runtime has an upper limit on a dimension of the image it can handle. If bigger, will throw this error.

<a name="mimeTypes-property" />
### [mimeTypes](/moxiecode/plupload/blob/master/src/plupload.js#L241 "Defined at: src/plupload.js:241") 

Mime type lookup table.


<a name="methods" />
## Methods

<a name="typeOf-method-o" />
### [typeOf(o)](/moxiecode/plupload/blob/master/src/plupload.js#L255 "Defined at: src/plupload.js:255") `static`

Gets the true type of the built-in object (better version of typeof).

__Arguments__

* **o** `Object`  
Object to check.

<a name="extend-method-targetobj" />
### [extend(target, obj)](/moxiecode/plupload/blob/master/src/plupload.js#L266 "Defined at: src/plupload.js:266") `static`

Extends the specified object with another object.

__Arguments__

* **target** `Object`  
Object to extend.
* **obj** `Object..`  
Multiple objects to extend with.

<a name="guid-method" />
### [guid()](/moxiecode/plupload/blob/master/src/plupload.js#L277 "Defined at: src/plupload.js:277") `static`

Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact millisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an asteriod. You can also if you want to be 100% sure set the plupload.guidPrefix property
to an user unique key.


