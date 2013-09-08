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
### [File(file)](/moxiecode/plupload/blob/master/src/plupload.js#L1857 "Defined at: src/plupload.js:1857") 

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
### [id](/moxiecode/plupload/blob/master/src/plupload.js#L1874 "Defined at: src/plupload.js:1874") 

File id this is a globally unique id for the specific file.

<a name="name-property" />
### [name](/moxiecode/plupload/blob/master/src/plupload.js#L1882 "Defined at: src/plupload.js:1882") 

File name for example "myfile.gif".

<a name="type-property" />
### [type](/moxiecode/plupload/blob/master/src/plupload.js#L1890 "Defined at: src/plupload.js:1890") 

File type, `e.g image/jpeg`

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/plupload.js#L1898 "Defined at: src/plupload.js:1898") 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />
### [origSize](/moxiecode/plupload/blob/master/src/plupload.js#L1906 "Defined at: src/plupload.js:1906") 

Original file size in bytes.

<a name="loaded-property" />
### [loaded](/moxiecode/plupload/blob/master/src/plupload.js#L1914 "Defined at: src/plupload.js:1914") 

Number of bytes uploaded of the files total size.

<a name="percent-property" />
### [percent](/moxiecode/plupload/blob/master/src/plupload.js#L1922 "Defined at: src/plupload.js:1922") 

Number of percentage uploaded of the file.

<a name="status-property" />
### [status](/moxiecode/plupload/blob/master/src/plupload.js#L1930 "Defined at: src/plupload.js:1930") 

Status constant matching the plupload states QUEUED, UPLOADING, FAILED, DONE.

<a name="lastModifiedDate-property" />
### [lastModifiedDate](/moxiecode/plupload/blob/master/src/plupload.js#L1939 "Defined at: src/plupload.js:1939") 

Date of last modification.


<a name="methods" />
## Methods

<a name="getNative--method" />
### [getNative()](/moxiecode/plupload/blob/master/src/plupload.js#L1947 "Defined at: src/plupload.js:1947") 

Returns native window.File object, when it's available.

<a name="getSource--method" />
### [getSource()](/moxiecode/plupload/blob/master/src/plupload.js#L1958 "Defined at: src/plupload.js:1958") 

Returns mOxie.File - unified wrapper object that can be used across runtimes.

<a name="destroy--method" />
### [destroy()](/moxiecode/plupload/blob/master/src/plupload.js#L1971 "Defined at: src/plupload.js:1971") 

Destroys plupload.File object.


