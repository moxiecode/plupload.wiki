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
* [Methods](#methods)
	* [getNative()](#getNative--method) 
	* [getSource()](#getSource--method) 
	* [destroy()](#destroy--method) 

## Constructor
<a name="File-file-method" />
### [File(file)](/moxiecode/plupload/blob/master/src/plupload.js#L1776 "Defined at: src/plupload.js:1776") 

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
### [id](/moxiecode/plupload/blob/master/src/plupload.js#L1793 "Defined at: src/plupload.js:1793") 

File id this is a globally unique id for the specific file.

<a name="name-property" />
### [name](/moxiecode/plupload/blob/master/src/plupload.js#L1801 "Defined at: src/plupload.js:1801") 

File name for example "myfile.gif".

<a name="type-property" />
### [type](/moxiecode/plupload/blob/master/src/plupload.js#L1809 "Defined at: src/plupload.js:1809") 

File type, `e.g image/jpeg`

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/plupload.js#L1817 "Defined at: src/plupload.js:1817") 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />
### [origSize](/moxiecode/plupload/blob/master/src/plupload.js#L1825 "Defined at: src/plupload.js:1825") 

Original file size in bytes.

<a name="loaded-property" />
### [loaded](/moxiecode/plupload/blob/master/src/plupload.js#L1833 "Defined at: src/plupload.js:1833") 

Number of bytes uploaded of the files total size.

<a name="percent-property" />
### [percent](/moxiecode/plupload/blob/master/src/plupload.js#L1841 "Defined at: src/plupload.js:1841") 

Number of percentage uploaded of the file.

<a name="status-property" />
### [status](/moxiecode/plupload/blob/master/src/plupload.js#L1849 "Defined at: src/plupload.js:1849") 

Status constant matching the plupload states QUEUED, UPLOADING, FAILED, DONE.


<a name="methods" />
## Methods

<a name="getNative--method" />
### [getNative()](/moxiecode/plupload/blob/master/src/plupload.js#L1858 "Defined at: src/plupload.js:1858") 

Returns native window.File object, when it's available.

<a name="getSource--method" />
### [getSource()](/moxiecode/plupload/blob/master/src/plupload.js#L1869 "Defined at: src/plupload.js:1869") 

Returns mOxie.File - unified wrapper object that can be used across runtimes.

<a name="destroy--method" />
### [destroy()](/moxiecode/plupload/blob/master/src/plupload.js#L1882 "Defined at: src/plupload.js:1882") 

Destroys plupload.File object.


