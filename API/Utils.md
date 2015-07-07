_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)
* [Methods](#methods)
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

<a name="methods" />
## Methods

<a name="get-method-id" />
### [get(id)](/moxiecode/plupload/blob/master/src/plupload.js#L290 "Defined at: src/plupload.js:290") 

Get array of DOM Elements by their ids.

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="each-method-objcallback" />
### [each(obj, callback)](/moxiecode/plupload/blob/master/src/plupload.js#L316 "Defined at: src/plupload.js:316") `static`

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="getPos-method-noderoot" />
### [getPos(node, root)](/moxiecode/plupload/blob/master/src/plupload.js#L327 "Defined at: src/plupload.js:327") `static`

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-method-node" />
### [getSize(node)](/moxiecode/plupload/blob/master/src/plupload.js#L338 "Defined at: src/plupload.js:338") `static`

Returns the size of the specified node in pixels.

__Arguments__

* **node** `Node`  
Node to get the size of.

<a name="xmlEncode-method-s" />
### [xmlEncode(s)](/moxiecode/plupload/blob/master/src/plupload.js#L348 "Defined at: src/plupload.js:348") `static`

Encodes the specified string.

__Arguments__

* **s** `String`  
String to encode.

<a name="toArray-method-obj" />
### [toArray(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L364 "Defined at: src/plupload.js:364") `static`

Forces anything into an array.

__Arguments__

* **obj** `Object`  
Object with length field.

<a name="inArray-method-needlearray" />
### [inArray(needle, array)](/moxiecode/plupload/blob/master/src/plupload.js#L374 "Defined at: src/plupload.js:374") `static`

Find an element in array and return its index if present, otherwise return -1.

__Arguments__

* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="addI18n-method-pack" />
### [addI18n(pack)](/moxiecode/plupload/blob/master/src/plupload.js#L385 "Defined at: src/plupload.js:385") `static`

Extends the language pack object with new items.

__Arguments__

* **pack** `Object`  
Language pack items to add.

<a name="translate-method-str" />
### [translate(str)](/moxiecode/plupload/blob/master/src/plupload.js#L395 "Defined at: src/plupload.js:395") `static`

Translates the specified string by checking for the english string in the language pack lookup.

__Arguments__

* **str** `String`  
String to look for.

<a name="isEmptyObj-method-obj" />
### [isEmptyObj(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L405 "Defined at: src/plupload.js:405") `static`

Checks if object is empty.

__Arguments__

* **obj** `Object`  
Object to check.

<a name="hasClass-method-objname" />
### [hasClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L415 "Defined at: src/plupload.js:415") `static`

Checks if specified DOM element has specified class.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-method-objname" />
### [addClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L425 "Defined at: src/plupload.js:425") `static`

Adds specified className to specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-method-objname" />
### [removeClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L435 "Defined at: src/plupload.js:435") `static`

Removes specified className from specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-method-objname" />
### [getStyle(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L445 "Defined at: src/plupload.js:445") `static`

Returns a given computed style of a DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="addEvent-method-objnamecallbackoptional" />
### [addEvent(obj, name, callback, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L455 "Defined at: src/plupload.js:455") `static`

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
### [removeEvent(obj, name, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L468 "Defined at: src/plupload.js:468") `static`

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
### [removeAllEvents(obj, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L480 "Defined at: src/plupload.js:480") `static`

Remove all kind of events from the specified object

__Arguments__

* **obj** `Object`  
DOM element to remove event listeners from.
* **(optional)** `String`  
unique key to match, when removing events.

<a name="cleanName-method-s" />
### [cleanName(s)](/moxiecode/plupload/blob/master/src/plupload.js#L490 "Defined at: src/plupload.js:490") `static`

Cleans the specified name from national characters (diacritics). The result will be a name with only a-z, 0-9 and _.

__Arguments__

* **s** `String`  
String to clean up.

<a name="buildUrl-method-urlitems" />
### [buildUrl(url, items)](/moxiecode/plupload/blob/master/src/plupload.js#L525 "Defined at: src/plupload.js:525") `static`

Builds a full url out of a base URL and an object with items to append as query string items.

__Arguments__

* **url** `String`  
Base URL to append query string items to.
* **items** `Object`  
Name/value object to serialize as a querystring.

<a name="formatSize-method-size" />
### [formatSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L548 "Defined at: src/plupload.js:548") `static`

Formats the specified number as a size string for example 1024 becomes 1 KB.

__Arguments__

* **size** `Number`  
Size to format as string.

<a name="parseSize-method-size" />
### [parseSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L592 "Defined at: src/plupload.js:592") `static`

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* **size** `String|Number`  
String to parse or number to just pass through.

<a name="predictRuntime-method-configruntimes" />
### [predictRuntime(config, [runtimes])](/moxiecode/plupload/blob/master/src/plupload.js#L603 "Defined at: src/plupload.js:603") `static`

A way to predict what runtime will be choosen in the current environment with the
specified settings.

__Arguments__

* **config** `Object|String`  
Plupload settings to check
* **[runtimes]** `String`  
Comma-separated list of runtimes to check against

<a name="addFileFilter-method-namecb" />
### [addFileFilter(name, cb)](/moxiecode/plupload/blob/master/src/plupload.js#L622 "Defined at: src/plupload.js:622") `static`

Registers a filter that will be executed for each file added to the queue.
If callback returns false, file will not be added.

Callback receives two arguments: a value for the filter as it was specified in settings.filters
and a file to be filtered. Callback is executed in the context of uploader instance.

__Arguments__

* **name** `String`  
Name of the filter by which it can be referenced in settings.filters
* **cb** `String`  
Callback - the actual routine that every added file must pass


