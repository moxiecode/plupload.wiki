_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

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
### [File(file)](/moxiecode/plupload/blob/master/src/plupload.js#L2157 "Defined at: src/plupload.js:2157") 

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
### [id](/moxiecode/plupload/blob/master/src/plupload.js#L2174 "Defined at: src/plupload.js:2174") 

File id this is a globally unique id for the specific file.

<a name="name-property" />
### [name](/moxiecode/plupload/blob/master/src/plupload.js#L2182 "Defined at: src/plupload.js:2182") 

File name for example "myfile.gif".

<a name="type-property" />
### [type](/moxiecode/plupload/blob/master/src/plupload.js#L2190 "Defined at: src/plupload.js:2190") 

File type, `e.g image/jpeg`

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/plupload.js#L2198 "Defined at: src/plupload.js:2198") 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />
### [origSize](/moxiecode/plupload/blob/master/src/plupload.js#L2206 "Defined at: src/plupload.js:2206") 

Original file size in bytes.

<a name="loaded-property" />
### [loaded](/moxiecode/plupload/blob/master/src/plupload.js#L2214 "Defined at: src/plupload.js:2214") 

Number of bytes uploaded of the files total size.

<a name="percent-property" />
### [percent](/moxiecode/plupload/blob/master/src/plupload.js#L2222 "Defined at: src/plupload.js:2222") 

Number of percentage uploaded of the file.

<a name="status-property" />
### [status](/moxiecode/plupload/blob/master/src/plupload.js#L2230 "Defined at: src/plupload.js:2230") 

Status constant matching the plupload states QUEUED, UPLOADING, FAILED, DONE.

<a name="lastModifiedDate-property" />
### [lastModifiedDate](/moxiecode/plupload/blob/master/src/plupload.js#L2239 "Defined at: src/plupload.js:2239") 

Date of last modification.


<a name="methods" />
## Methods

<a name="getNative-method" />
### [getNative()](/moxiecode/plupload/blob/master/src/plupload.js#L2247 "Defined at: src/plupload.js:2247") 

Returns native window.File object, when it's available.

<a name="getSource-method" />
### [getSource()](/moxiecode/plupload/blob/master/src/plupload.js#L2258 "Defined at: src/plupload.js:2258") 

Returns mOxie.File - unified wrapper object that can be used across runtimes.

<a name="destroy-method" />
### [destroy()](/moxiecode/plupload/blob/master/src/plupload.js#L2271 "Defined at: src/plupload.js:2271") 

Destroys plupload.File object.


