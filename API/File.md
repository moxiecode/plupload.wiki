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
### [File(file)](/moxiecode/plupload/blob/master/src/plupload.js#L1734 "Defined at: src/plupload.js:1734") 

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
### [id](/moxiecode/plupload/blob/master/src/plupload.js#L1751 "Defined at: src/plupload.js:1751") 

File id this is a globally unique id for the specific file.

<a name="name-property" />
### [name](/moxiecode/plupload/blob/master/src/plupload.js#L1759 "Defined at: src/plupload.js:1759") 

File name for example "myfile.gif".

<a name="type-property" />
### [type](/moxiecode/plupload/blob/master/src/plupload.js#L1767 "Defined at: src/plupload.js:1767") 

File type, `e.g image/jpeg`

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/plupload.js#L1775 "Defined at: src/plupload.js:1775") 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />
### [origSize](/moxiecode/plupload/blob/master/src/plupload.js#L1783 "Defined at: src/plupload.js:1783") 

Original file size in bytes.

<a name="loaded-property" />
### [loaded](/moxiecode/plupload/blob/master/src/plupload.js#L1791 "Defined at: src/plupload.js:1791") 

Number of bytes uploaded of the files total size.

<a name="percent-property" />
### [percent](/moxiecode/plupload/blob/master/src/plupload.js#L1799 "Defined at: src/plupload.js:1799") 

Number of percentage uploaded of the file.

<a name="status-property" />
### [status](/moxiecode/plupload/blob/master/src/plupload.js#L1807 "Defined at: src/plupload.js:1807") 

Status constant matching the plupload states QUEUED, UPLOADING, FAILED, DONE.


<a name="methods" />
## Methods

<a name="getNative--method" />
### [getNative()](/moxiecode/plupload/blob/master/src/plupload.js#L1816 "Defined at: src/plupload.js:1816") 

Returns native window.File object, when it's available.

<a name="getSource--method" />
### [getSource()](/moxiecode/plupload/blob/master/src/plupload.js#L1827 "Defined at: src/plupload.js:1827") 

Returns mOxie.File - unified wrapper object that can be used across runtimes.

<a name="destroy--method" />
### [destroy()](/moxiecode/plupload/blob/master/src/plupload.js#L1840 "Defined at: src/plupload.js:1840") 

Destroys plupload.File object.


