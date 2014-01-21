### Table of Contents
* [Constructor](#File-method)
* [Properties](#properties)
	* [id](#id-property) 
	* [name](#name-property) 
	* [type](#type-property) 
	* [size](#size-property) 
	* [origSize](#origSize-property) 
	* [loaded](#loaded-property) 
	* [percent](#percent-property) 
	* [status](#status-property) 
	* [lastModifiedDate](#lastModifiedDate-property) 
* [Methods](#methods)
	* [getNative()](#getNative--method) 
	* [getSource()](#getSource--method) 
	* [destroy()](#destroy--method) 

## Constructor
<a name="File-file-method" />
### [File(file)](/moxiecode/plupload/blob/master/src/plupload.js#L2045 "Defined at: src/plupload.js:2045") 

Constructs a new file instance.

__Arguments__

* **file** `Object`  
Object containing file properties
	* **name** `String`  
	Name of the file.
	* **size** `Number`  
	File size.

<a name="properties" />
## Properties

<a name="id-property" />
### [id](/moxiecode/plupload/blob/master/src/plupload.js#L2062 "Defined at: src/plupload.js:2062") 

File id this is a globally unique id for the specific file.

<a name="name-property" />
### [name](/moxiecode/plupload/blob/master/src/plupload.js#L2070 "Defined at: src/plupload.js:2070") 

File name for example "myfile.gif".

<a name="type-property" />
### [type](/moxiecode/plupload/blob/master/src/plupload.js#L2078 "Defined at: src/plupload.js:2078") 

File type, `e.g image/jpeg`

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/plupload.js#L2086 "Defined at: src/plupload.js:2086") 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />
### [origSize](/moxiecode/plupload/blob/master/src/plupload.js#L2094 "Defined at: src/plupload.js:2094") 

Original file size in bytes.

<a name="loaded-property" />
### [loaded](/moxiecode/plupload/blob/master/src/plupload.js#L2102 "Defined at: src/plupload.js:2102") 

Number of bytes uploaded of the files total size.

<a name="percent-property" />
### [percent](/moxiecode/plupload/blob/master/src/plupload.js#L2110 "Defined at: src/plupload.js:2110") 

Number of percentage uploaded of the file.

<a name="status-property" />
### [status](/moxiecode/plupload/blob/master/src/plupload.js#L2118 "Defined at: src/plupload.js:2118") 

Status constant matching the plupload states QUEUED, UPLOADING, FAILED, DONE.

<a name="lastModifiedDate-property" />
### [lastModifiedDate](/moxiecode/plupload/blob/master/src/plupload.js#L2127 "Defined at: src/plupload.js:2127") 

Date of last modification.


<a name="methods" />
## Methods

<a name="getNative--method" />
### [getNative()](/moxiecode/plupload/blob/master/src/plupload.js#L2135 "Defined at: src/plupload.js:2135") 

Returns native window.File object, when it's available.

<a name="getSource--method" />
### [getSource()](/moxiecode/plupload/blob/master/src/plupload.js#L2146 "Defined at: src/plupload.js:2146") 

Returns mOxie.File - unified wrapper object that can be used across runtimes.

<a name="destroy--method" />
### [destroy()](/moxiecode/plupload/blob/master/src/plupload.js#L2159 "Defined at: src/plupload.js:2159") 

Destroys plupload.File object.


