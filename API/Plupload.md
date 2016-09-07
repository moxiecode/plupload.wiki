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
	* [get(id)](#get-method-id) 
	* [get(id)](#get-method-id) 
	* [each(obj, callback)](#each-method-objcallback) `static`
	* [getPos(node, root)](#getPos-method-noderoot) `static`
	* [getSize(node)](#getSize-method-node) `static`
	* [xmlEncode(s)](#xmlEncode-method-s) `static`
	* [toArray(obj)](#toArray-method-obj) `static`
	* [inArray(needle, array)](#inArray-method-needlearray) `static`
	* [addI18n(pack)](#addI18n-method-pack) `static`
	* [translate(str)](#translate-method-str) `static`
	* [isEmptyObj(obj)](#isEmptyObj-method-obj) `static`
	* [hasClass(obj, name)](#hasClass-method-objname) `static`
	* [addClass(obj, name)](#addClass-method-objname) `static`
	* [removeClass(obj, name)](#removeClass-method-objname) `static`
	* [getStyle(obj, name)](#getStyle-method-objname) `static`
	* [addEvent(obj, name, callback, (optional))](#addEvent-method-objnamecallbackoptional) `static`
	* [removeEvent(obj, name, (optional))](#removeEvent-method-objnameoptional) `static`
	* [removeAllEvents(obj, (optional))](#removeAllEvents-method-objoptional) `static`
	* [cleanName(s)](#cleanName-method-s) `static`
	* [buildUrl(url, items)](#buildUrl-method-urlitems) `static`
	* [formatSize(size)](#formatSize-method-size) `static`
	* [parseSize(size)](#parseSize-method-size) `static`
	* [predictRuntime(config, [runtimes])](#predictRuntime-method-configruntimes) `static`
	* [addFileFilter(name, cb)](#addFileFilter-method-namecb) `static`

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

<a name="get-method-id" />
### [get(id)](/moxiecode/plupload/blob/master/src/plupload.js#L290 "Defined at: src/plupload.js:290") 

Get array of DOM Elements by their ids.

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="get-method-id" />
### [get(id)](/moxiecode/plupload/blob/master/src/plupload.js#L315 "Defined at: src/plupload.js:315") 

Get DOM element by id

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="each-method-objcallback" />
### [each(obj, callback)](/moxiecode/plupload/blob/master/src/plupload.js#L324 "Defined at: src/plupload.js:324") `static`

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="getPos-method-noderoot" />
### [getPos(node, root)](/moxiecode/plupload/blob/master/src/plupload.js#L335 "Defined at: src/plupload.js:335") `static`

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-method-node" />
### [getSize(node)](/moxiecode/plupload/blob/master/src/plupload.js#L346 "Defined at: src/plupload.js:346") `static`

Returns the size of the specified node in pixels.

__Arguments__

* **node** `Node`  
Node to get the size of.

<a name="xmlEncode-method-s" />
### [xmlEncode(s)](/moxiecode/plupload/blob/master/src/plupload.js#L356 "Defined at: src/plupload.js:356") `static`

Encodes the specified string.

__Arguments__

* **s** `String`  
String to encode.

<a name="toArray-method-obj" />
### [toArray(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L372 "Defined at: src/plupload.js:372") `static`

Forces anything into an array.

__Arguments__

* **obj** `Object`  
Object with length field.

<a name="inArray-method-needlearray" />
### [inArray(needle, array)](/moxiecode/plupload/blob/master/src/plupload.js#L382 "Defined at: src/plupload.js:382") `static`

Find an element in array and return its index if present, otherwise return -1.

__Arguments__

* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="addI18n-method-pack" />
### [addI18n(pack)](/moxiecode/plupload/blob/master/src/plupload.js#L393 "Defined at: src/plupload.js:393") `static`

Extends the language pack object with new items.

__Arguments__

* **pack** `Object`  
Language pack items to add.

<a name="translate-method-str" />
### [translate(str)](/moxiecode/plupload/blob/master/src/plupload.js#L403 "Defined at: src/plupload.js:403") `static`

Translates the specified string by checking for the english string in the language pack lookup.

__Arguments__

* **str** `String`  
String to look for.

<a name="isEmptyObj-method-obj" />
### [isEmptyObj(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L413 "Defined at: src/plupload.js:413") `static`

Checks if object is empty.

__Arguments__

* **obj** `Object`  
Object to check.

<a name="hasClass-method-objname" />
### [hasClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L423 "Defined at: src/plupload.js:423") `static`

Checks if specified DOM element has specified class.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-method-objname" />
### [addClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L433 "Defined at: src/plupload.js:433") `static`

Adds specified className to specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-method-objname" />
### [removeClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L443 "Defined at: src/plupload.js:443") `static`

Removes specified className from specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-method-objname" />
### [getStyle(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L453 "Defined at: src/plupload.js:453") `static`

Returns a given computed style of a DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="addEvent-method-objnamecallbackoptional" />
### [addEvent(obj, name, callback, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L463 "Defined at: src/plupload.js:463") `static`

Adds an event handler to the specified object and store reference to the handler
in objects internal Plupload registry (@see removeEvent).

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Name to add event listener to.
* **callback** `Function`  
Function to call when event occurs.
* **(optional)** `String`  
key that might be used to add specifity to the event record.

<a name="removeEvent-method-objnameoptional" />
### [removeEvent(obj, name, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L476 "Defined at: src/plupload.js:476") `static`

Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

__Arguments__

* **obj** `Object`  
DOM element to remove event listener(s) from.
* **name** `String`  
Name of event listener to remove.
* **(optional)** `Function|String`  
might be a callback or unique key to match.

<a name="removeAllEvents-method-objoptional" />
### [removeAllEvents(obj, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L488 "Defined at: src/plupload.js:488") `static`

Remove all kind of events from the specified object

__Arguments__

* **obj** `Object`  
DOM element to remove event listeners from.
* **(optional)** `String`  
unique key to match, when removing events.

<a name="cleanName-method-s" />
### [cleanName(s)](/moxiecode/plupload/blob/master/src/plupload.js#L498 "Defined at: src/plupload.js:498") `static`

Cleans the specified name from national characters (diacritics). The result will be a name with only a-z, 0-9 and _.

__Arguments__

* **s** `String`  
String to clean up.

<a name="buildUrl-method-urlitems" />
### [buildUrl(url, items)](/moxiecode/plupload/blob/master/src/plupload.js#L533 "Defined at: src/plupload.js:533") `static`

Builds a full url out of a base URL and an object with items to append as query string items.

__Arguments__

* **url** `String`  
Base URL to append query string items to.
* **items** `Object`  
Name/value object to serialize as a querystring.

<a name="formatSize-method-size" />
### [formatSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L556 "Defined at: src/plupload.js:556") `static`

Formats the specified number as a size string for example 1024 becomes 1 KB.

__Arguments__

* **size** `Number`  
Size to format as string.

<a name="parseSize-method-size" />
### [parseSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L600 "Defined at: src/plupload.js:600") `static`

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* **size** `String|Number`  
String to parse or number to just pass through.

<a name="predictRuntime-method-configruntimes" />
### [predictRuntime(config, [runtimes])](/moxiecode/plupload/blob/master/src/plupload.js#L611 "Defined at: src/plupload.js:611") `static`

A way to predict what runtime will be choosen in the current environment with the
specified settings.

__Arguments__

* **config** `Object|String`  
Plupload settings to check
* **[runtimes]** `String`  
Comma-separated list of runtimes to check against

<a name="addFileFilter-method-namecb" />
### [addFileFilter(name, cb)](/moxiecode/plupload/blob/master/src/plupload.js#L630 "Defined at: src/plupload.js:630") `static`

Registers a filter that will be executed for each file added to the queue.
If callback returns false, file will not be added.

Callback receives two arguments: a value for the filter as it was specified in settings.filters
and a file to be filtered. Callback is executed in the context of uploader instance.

__Arguments__

* **name** `String`  
Name of the filter by which it can be referenced in settings.filters
* **cb** `String`  
Callback - the actual routine that every added file must pass


