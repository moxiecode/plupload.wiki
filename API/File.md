_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Module: _File_

### Table of Contents
* [Constructor](#Constructor-method)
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
	* [getNative()](#getNative-method)  
	* [getSource()](#getSource-method)  
	* [destroy()](#destroy-method)  

## Constructor
<a name="Constructor-method" />

### [File(file)](/moxiecode/plupload/blob/master/src\plupload.js#L2235 "Defined at: src\plupload.js:2235") 

Constructs a new file instance.

__Arguments__

* **file** `Object`  
Object containing file properties
	* **name** `String`  
	Name of the file.
	* **size** `Number`  
	File size.

## Properties

<a name="id-property" />

### [id](/moxiecode/plupload/blob/master/src\plupload.js#L2252 "Defined at: src\plupload.js:2252") 
##### 

File id this is a globally unique id for the specific file.

<a name="name-property" />

### [name](/moxiecode/plupload/blob/master/src\plupload.js#L2260 "Defined at: src\plupload.js:2260") 
##### 

File name for example "myfile.gif".

<a name="type-property" />

### [type](/moxiecode/plupload/blob/master/src\plupload.js#L2268 "Defined at: src\plupload.js:2268") 
##### 

File type, `e.g image/jpeg`

<a name="size-property" />

### [size](/moxiecode/plupload/blob/master/src\plupload.js#L2276 "Defined at: src\plupload.js:2276") 
##### 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />

### [origSize](/moxiecode/plupload/blob/master/src\plupload.js#L2284 "Defined at: src\plupload.js:2284") 
##### 

Original file size in bytes.

<a name="loaded-property" />

### [loaded](/moxiecode/plupload/blob/master/src\plupload.js#L2292 "Defined at: src\plupload.js:2292") 
##### 

Number of bytes uploaded of the files total size.

<a name="percent-property" />

### [percent](/moxiecode/plupload/blob/master/src\plupload.js#L2300 "Defined at: src\plupload.js:2300") 
##### 

Number of percentage uploaded of the file.

<a name="status-property" />

### [status](/moxiecode/plupload/blob/master/src\plupload.js#L2308 "Defined at: src\plupload.js:2308") 
##### 

Status constant matching the plupload states QUEUED, UPLOADING, FAILED, DONE.

<a name="lastModifiedDate-property" />

### [lastModifiedDate](/moxiecode/plupload/blob/master/src\plupload.js#L2317 "Defined at: src\plupload.js:2317") 
##### 

Date of last modification.


## Methods

<a name="getNative-method" />

### [getNative()](/moxiecode/plupload/blob/master/src\plupload.js#L2334 "Defined at: src\plupload.js:2334") 
##### 

Returns native window.File object, when it's available.

<a name="getSource-method" />

### [getSource()](/moxiecode/plupload/blob/master/src\plupload.js#L2345 "Defined at: src\plupload.js:2345") 
##### 

Returns mOxie.File - unified wrapper object that can be used across runtimes.

<a name="destroy-method" />

### [destroy()](/moxiecode/plupload/blob/master/src\plupload.js#L2358 "Defined at: src\plupload.js:2358") 
##### 

Destroys plupload.File object.


