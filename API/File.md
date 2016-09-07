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
### [File(file)](/moxiecode/plupload/blob/master/src/plupload.js#L2168 "Defined at: src/plupload.js:2168") 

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
### [id](/moxiecode/plupload/blob/master/src/plupload.js#L2185 "Defined at: src/plupload.js:2185") 

File id this is a globally unique id for the specific file.

<a name="name-property" />
### [name](/moxiecode/plupload/blob/master/src/plupload.js#L2193 "Defined at: src/plupload.js:2193") 

File name for example "myfile.gif".

<a name="type-property" />
### [type](/moxiecode/plupload/blob/master/src/plupload.js#L2201 "Defined at: src/plupload.js:2201") 

File type, `e.g image/jpeg`

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/plupload.js#L2209 "Defined at: src/plupload.js:2209") 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />
### [origSize](/moxiecode/plupload/blob/master/src/plupload.js#L2217 "Defined at: src/plupload.js:2217") 

Original file size in bytes.

<a name="loaded-property" />
### [loaded](/moxiecode/plupload/blob/master/src/plupload.js#L2225 "Defined at: src/plupload.js:2225") 

Number of bytes uploaded of the files total size.

<a name="percent-property" />
### [percent](/moxiecode/plupload/blob/master/src/plupload.js#L2233 "Defined at: src/plupload.js:2233") 

Number of percentage uploaded of the file.

<a name="status-property" />
### [status](/moxiecode/plupload/blob/master/src/plupload.js#L2241 "Defined at: src/plupload.js:2241") 

Status constant matching the plupload states QUEUED, UPLOADING, FAILED, DONE.

<a name="lastModifiedDate-property" />
### [lastModifiedDate](/moxiecode/plupload/blob/master/src/plupload.js#L2250 "Defined at: src/plupload.js:2250") 

Date of last modification.


<a name="methods" />
## Methods

<a name="getNative-method" />
### [getNative()](/moxiecode/plupload/blob/master/src/plupload.js#L2258 "Defined at: src/plupload.js:2258") 

Returns native window.File object, when it's available.

<a name="getSource-method" />
### [getSource()](/moxiecode/plupload/blob/master/src/plupload.js#L2269 "Defined at: src/plupload.js:2269") 

Returns mOxie.File - unified wrapper object that can be used across runtimes.

<a name="destroy-method" />
### [destroy()](/moxiecode/plupload/blob/master/src/plupload.js#L2282 "Defined at: src/plupload.js:2282") 

Destroys plupload.File object.


