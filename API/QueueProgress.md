### Table of Contents
* [Constructor](#QueueProgress-method)
* [Properties](#properties)
	* [size](#size-property) 
	* [loaded](#loaded-property) 
	* [uploaded](#uploaded-property) 
	* [failed](#failed-property) 
	* [queued](#queued-property) 
	* [percent](#percent-property) 
	* [bytesPerSec](#bytesPerSec-property) 
* [Methods](#methods)
	* [reset()](#reset--method) 

## Constructor
<a name="QueueProgress--method" />
### [QueueProgress()](/moxiecode/plupload/blob/master/src/plupload.js#L1992 "Defined at: src/plupload.js:1992") 

Constructs a queue progress.

<a name="properties" />
## Properties

<a name="size-property" />
### [size](/moxiecode/plupload/blob/master/src/plupload.js#L2001 "Defined at: src/plupload.js:2001") 

Total queue file size.

<a name="loaded-property" />
### [loaded](/moxiecode/plupload/blob/master/src/plupload.js#L2009 "Defined at: src/plupload.js:2009") 

Total bytes uploaded.

<a name="uploaded-property" />
### [uploaded](/moxiecode/plupload/blob/master/src/plupload.js#L2017 "Defined at: src/plupload.js:2017") 

Number of files uploaded.

<a name="failed-property" />
### [failed](/moxiecode/plupload/blob/master/src/plupload.js#L2025 "Defined at: src/plupload.js:2025") 

Number of files failed to upload.

<a name="queued-property" />
### [queued](/moxiecode/plupload/blob/master/src/plupload.js#L2033 "Defined at: src/plupload.js:2033") 

Number of files yet to be uploaded.

<a name="percent-property" />
### [percent](/moxiecode/plupload/blob/master/src/plupload.js#L2041 "Defined at: src/plupload.js:2041") 

Total percent of the uploaded bytes.

<a name="bytesPerSec-property" />
### [bytesPerSec](/moxiecode/plupload/blob/master/src/plupload.js#L2049 "Defined at: src/plupload.js:2049") 

Bytes uploaded per second.


<a name="methods" />
## Methods

<a name="reset--method" />
### [reset()](/moxiecode/plupload/blob/master/src/plupload.js#L2057 "Defined at: src/plupload.js:2057") 

Resets the progress to it's initial values.


