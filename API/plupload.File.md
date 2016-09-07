_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)
* [Properties](#properties)
	* [id](#id-property)  *(depricated)*
	* [uid](#uid-property)  
	* [name](#name-property)  
	* [target_name](#target_name-property)  *(depricated: use name)*
	* [type](#type-property)  
	* [size](#size-property)  
	* [origSize](#origSize-property)  
* [Methods](#methods)
	* [getSource()](#getSource-method)  
	* [getNative()](#getNative-method)  *(depricated)*

## Constructor
<a name="Constructor-method" />
### [plupload.File()](/moxiecode/plupload/blob/master/src/File.js#L11 "Defined at: src/File.js:11") 



<a name="properties" />
## Properties

<a name="id-property" />
### [id](/moxiecode/plupload/blob/master/src/File.js#L33 "Defined at: src/File.js:33") 
##### *(depricated)*

For backward compatibility

<a name="uid-property" />
### [uid](/moxiecode/plupload/blob/master/src/File.js#L42 "Defined at: src/File.js:42") 
##### 

Unique identifier

<a name="name-property" />
### [name](/moxiecode/plupload/blob/master/src/File.js#L50 "Defined at: src/File.js:50") 
##### 

When send_file_name is set to true, will be sent with the request as `name` param.
Can be used on server-side to override original file name.

<a name="target_name-property" />
### [target_name](/moxiecode/plupload/blob/master/src/File.js#L59 "Defined at: src/File.js:59") 
##### *(depricated: use name)*



<a name="type-property" />
### [type](/moxiecode/plupload/blob/master/src/File.js#L66 "Defined at: src/File.js:66") 
##### 

File type, `e.g image/jpeg`

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/File.js#L74 "Defined at: src/File.js:74") 
##### 

File size in bytes (may change after client-side manupilation).

<a name="origSize-property" />
### [origSize](/moxiecode/plupload/blob/master/src/File.js#L82 "Defined at: src/File.js:82") 
##### 

Original file size in bytes.


<a name="methods" />
## Methods

<a name="getSource-method" />
### [getSource()](/moxiecode/plupload/blob/master/src/File.js#L107 "Defined at: src/File.js:107") 
##### 

Get the file for which this File is responsible

<a name="getNative-method" />
### [getNative()](/moxiecode/plupload/blob/master/src/File.js#L117 "Defined at: src/File.js:117") 
##### *(depricated)*

Returns file representation of the current runtime. For HTML5 runtime
this is going to be native browser File object
(for backward compatibility)


