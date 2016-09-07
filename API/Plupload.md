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
	* [OPTION_ERROR](#OPTION_ERROR-property) `static`
* [Methods](#methods)
	* [typeOf(o)](#typeOf-method-o) `static`
	* [extend(target, obj)](#extend-method-targetobj) `static`
	* [extendIf(target, [obj])](#extendIf-method-targetobj) `static`
	* [inSeries(queue, cb)](#inSeries-method-queuecb) `static`
	* [inParallel(queue, cb)](#inParallel-method-queuecb) `static`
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
	* [resolveUrl(url)](#resolveUrl-method-url) `static`
	* [parseSize(size)](#parseSize-method-size) `static`

<a name="properties" />
## Properties

<a name="VERSION-property" />
### [VERSION](/moxiecode/plupload/blob/master/src/plupload.js#L37 "Defined at: src/plupload.js:37") `static`

Plupload version will be replaced on build.

<a name="STOPPED-property" />
### [STOPPED](/moxiecode/plupload/blob/master/src/plupload.js#L47 "Defined at: src/plupload.js:47") `static`

The state of the queue before it has started and after it has finished

<a name="STARTED-property" />
### [STARTED](/moxiecode/plupload/blob/master/src/plupload.js#L56 "Defined at: src/plupload.js:56") `static`

Upload process is running

<a name="QUEUED-property" />
### [QUEUED](/moxiecode/plupload/blob/master/src/plupload.js#L65 "Defined at: src/plupload.js:65") `static`

File is queued for upload

<a name="UPLOADING-property" />
### [UPLOADING](/moxiecode/plupload/blob/master/src/plupload.js#L74 "Defined at: src/plupload.js:74") `static`

File is being uploaded

<a name="FAILED-property" />
### [FAILED](/moxiecode/plupload/blob/master/src/plupload.js#L83 "Defined at: src/plupload.js:83") `static`

File has failed to be uploaded

<a name="DONE-property" />
### [DONE](/moxiecode/plupload/blob/master/src/plupload.js#L92 "Defined at: src/plupload.js:92") `static`

File has been uploaded successfully

<a name="GENERIC_ERROR-property" />
### [GENERIC_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L103 "Defined at: src/plupload.js:103") `static`

Generic error for example if an exception is thrown inside Silverlight.

<a name="HTTP_ERROR-property" />
### [HTTP_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L112 "Defined at: src/plupload.js:112") `static`

HTTP transport error. For example if the server produces a HTTP status other than 200.

<a name="IO_ERROR-property" />
### [IO_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L121 "Defined at: src/plupload.js:121") `static`

Generic I/O error. For example if it wasn't possible to open the file stream on local machine.

<a name="SECURITY_ERROR-property" />
### [SECURITY_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L130 "Defined at: src/plupload.js:130") `static`



<a name="INIT_ERROR-property" />
### [INIT_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L137 "Defined at: src/plupload.js:137") `static`

Initialization error. Will be triggered if no runtime was initialized.

<a name="FILE_SIZE_ERROR-property" />
### [FILE_SIZE_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L146 "Defined at: src/plupload.js:146") `static`

File size error. If the user selects a file that is too large it will be blocked and an error of this type will be triggered.

<a name="FILE_EXTENSION_ERROR-property" />
### [FILE_EXTENSION_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L155 "Defined at: src/plupload.js:155") `static`

File extension error. If the user selects a file that isn't valid according to the filters setting.

<a name="FILE_DUPLICATE_ERROR-property" />
### [FILE_DUPLICATE_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L164 "Defined at: src/plupload.js:164") `static`

Duplicate file error. If prevent_duplicates is set to true and user selects the same file again.

<a name="IMAGE_FORMAT_ERROR-property" />
### [IMAGE_FORMAT_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L173 "Defined at: src/plupload.js:173") `static`

Runtime will try to detect if image is proper one. Otherwise will throw this error.

<a name="MEMORY_ERROR-property" />
### [MEMORY_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L182 "Defined at: src/plupload.js:182") `static`

While working on files runtime may run out of memory and will throw this error.

<a name="IMAGE_DIMENSIONS_ERROR-property" />
### [IMAGE_DIMENSIONS_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L192 "Defined at: src/plupload.js:192") `static`

Each runtime has an upper limit on a dimension of the image it can handle. If bigger, will throw this error.

<a name="OPTION_ERROR-property" />
### [OPTION_ERROR](/moxiecode/plupload/blob/master/src/plupload.js#L202 "Defined at: src/plupload.js:202") `static`

Invalid option error. Will be thrown if user tries to alter the option that cannot be changed without
uploader reinitialisation.


<a name="methods" />
## Methods

<a name="typeOf-method-o" />
### [typeOf(o)](/moxiecode/plupload/blob/master/src/plupload.js#L217 "Defined at: src/plupload.js:217") `static`

Gets the true type of the built-in object (better version of typeof).

__Arguments__

* **o** `Object`  
Object to check.

<a name="extend-method-targetobj" />
### [extend(target, obj)](/moxiecode/plupload/blob/master/src/plupload.js#L228 "Defined at: src/plupload.js:228") `static`

Extends the specified object with another object.

__Arguments__

* **target** `Object`  
Object to extend.
* **obj** `Object..`  
Multiple objects to extend with.

<a name="extendIf-method-targetobj" />
### [extendIf(target, [obj])](/moxiecode/plupload/blob/master/src/plupload.js#L239 "Defined at: src/plupload.js:239") `static`

Extends the specified object with another object(s), but only if the property exists in the target.

__Arguments__

* **target** `Object`  
Object to extend.
* **[obj]** `Object`  
Multiple objects to extend with.

<a name="inSeries-method-queuecb" />
### [inSeries(queue, cb)](/moxiecode/plupload/blob/master/src/plupload.js#L250 "Defined at: src/plupload.js:250") `static`

Recieve an array of functions (usually async) to call in sequence, each  function
receives a callback as first argument that it should call, when it completes. Finally,
after everything is complete, main callback is called. Passing truthy value to the
callback as a first argument will interrupt the sequence and invoke main callback
immediately.

__Arguments__

* **queue** `Array`  
Array of functions to call in sequence
* **cb** `Function`  
Main callback that is called in the end, or in case of error

<a name="inParallel-method-queuecb" />
### [inParallel(queue, cb)](/moxiecode/plupload/blob/master/src/plupload.js#L264 "Defined at: src/plupload.js:264") `static`

Recieve an array of functions (usually async) to call in parallel, each  function
receives a callback as first argument that it should call, when it completes. After 
everything is complete, main callback is called. Passing truthy value to the
callback as a first argument will interrupt the process and invoke main callback
immediately.

__Arguments__

* **queue** `Array`  
Array of functions to call in sequence
* **cb** `Function`  
Main callback that is called in the end, or in case of erro

<a name="guid-method" />
### [guid()](/moxiecode/plupload/blob/master/src/plupload.js#L278 "Defined at: src/plupload.js:278") `static`

Generates an unique ID. This is 99.99% unique since it takes the current time and 5 random numbers.
The only way a user would be able to get the same ID is if the two persons at the same exact millisecond manages
to get 5 the same random numbers between 0-65535 it also uses a counter so each call will be guaranteed to be page unique.
It's more probable for the earth to be hit with an asteriod. You can also if you want to be 100% sure set the plupload.guidPrefix property
to an user unique key.

<a name="get-method-id" />
### [get(id)](/moxiecode/plupload/blob/master/src/plupload.js#L291 "Defined at: src/plupload.js:291") 

Get array of DOM Elements by their ids.

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="get-method-id" />
### [get(id)](/moxiecode/plupload/blob/master/src/plupload.js#L317 "Defined at: src/plupload.js:317") 

Get DOM element by id

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="each-method-objcallback" />
### [each(obj, callback)](/moxiecode/plupload/blob/master/src/plupload.js#L326 "Defined at: src/plupload.js:326") `static`

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="getPos-method-noderoot" />
### [getPos(node, root)](/moxiecode/plupload/blob/master/src/plupload.js#L337 "Defined at: src/plupload.js:337") `static`

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-method-node" />
### [getSize(node)](/moxiecode/plupload/blob/master/src/plupload.js#L348 "Defined at: src/plupload.js:348") `static`

Returns the size of the specified node in pixels.

__Arguments__

* **node** `Node`  
Node to get the size of.

<a name="xmlEncode-method-s" />
### [xmlEncode(s)](/moxiecode/plupload/blob/master/src/plupload.js#L358 "Defined at: src/plupload.js:358") `static`

Encodes the specified string.

__Arguments__

* **s** `String`  
String to encode.

<a name="toArray-method-obj" />
### [toArray(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L381 "Defined at: src/plupload.js:381") `static`

Forces anything into an array.

__Arguments__

* **obj** `Object`  
Object with length field.

<a name="inArray-method-needlearray" />
### [inArray(needle, array)](/moxiecode/plupload/blob/master/src/plupload.js#L391 "Defined at: src/plupload.js:391") `static`

Find an element in array and return its index if present, otherwise return -1.

__Arguments__

* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="addI18n-method-pack" />
### [addI18n(pack)](/moxiecode/plupload/blob/master/src/plupload.js#L402 "Defined at: src/plupload.js:402") `static`

Extends the language pack object with new items.

__Arguments__

* **pack** `Object`  
Language pack items to add.

<a name="translate-method-str" />
### [translate(str)](/moxiecode/plupload/blob/master/src/plupload.js#L412 "Defined at: src/plupload.js:412") `static`

Translates the specified string by checking for the english string in the language pack lookup.

__Arguments__

* **str** `String`  
String to look for.

<a name="isEmptyObj-method-obj" />
### [isEmptyObj(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L430 "Defined at: src/plupload.js:430") `static`

Checks if object is empty.

__Arguments__

* **obj** `Object`  
Object to check.

<a name="hasClass-method-objname" />
### [hasClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L440 "Defined at: src/plupload.js:440") `static`

Checks if specified DOM element has specified class.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-method-objname" />
### [addClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L450 "Defined at: src/plupload.js:450") `static`

Adds specified className to specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-method-objname" />
### [removeClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L460 "Defined at: src/plupload.js:460") `static`

Removes specified className from specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-method-objname" />
### [getStyle(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L470 "Defined at: src/plupload.js:470") `static`

Returns a given computed style of a DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="addEvent-method-objnamecallbackoptional" />
### [addEvent(obj, name, callback, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L480 "Defined at: src/plupload.js:480") `static`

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
### [removeEvent(obj, name, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L493 "Defined at: src/plupload.js:493") `static`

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
### [removeAllEvents(obj, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L505 "Defined at: src/plupload.js:505") `static`

Remove all kind of events from the specified object

__Arguments__

* **obj** `Object`  
DOM element to remove event listeners from.
* **(optional)** `String`  
unique key to match, when removing events.

<a name="cleanName-method-s" />
### [cleanName(s)](/moxiecode/plupload/blob/master/src/plupload.js#L515 "Defined at: src/plupload.js:515") `static`

Cleans the specified name from national characters (diacritics). The result will be a name with only a-z, 0-9 and _.

__Arguments__

* **s** `String`  
String to clean up.

<a name="buildUrl-method-urlitems" />
### [buildUrl(url, items)](/moxiecode/plupload/blob/master/src/plupload.js#L550 "Defined at: src/plupload.js:550") `static`

Builds a full url out of a base URL and an object with items to append as query string items.

__Arguments__

* **url** `String`  
Base URL to append query string items to.
* **items** `Object`  
Name/value object to serialize as a querystring.

<a name="formatSize-method-size" />
### [formatSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L573 "Defined at: src/plupload.js:573") `static`

Formats the specified number as a size string for example 1024 becomes 1 KB.

__Arguments__

* **size** `Number`  
Size to format as string.

<a name="resolveUrl-method-url" />
### [resolveUrl(url)](/moxiecode/plupload/blob/master/src/plupload.js#L616 "Defined at: src/plupload.js:616") `static`

Resolve url - among other things will turn relative url to absolute

__Arguments__

* **url** `String|Object`  
Either absolute or relative, or a result of parseUrl call

<a name="parseSize-method-size" />
### [parseSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L626 "Defined at: src/plupload.js:626") `static`

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* **size** `String|Number`  
String to parse or number to just pass through.


