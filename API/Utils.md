### Table of Contents
* [Constructor](#Utils-method)
* [Methods](#methods)
	* [get(id)](#get-id-method) 
	* [each(obj, callback)](#each-objcallback-method) `static`
	* [getPos(node, root)](#getPos-noderoot-method) `static`
	* [getSize(node)](#getSize-node-method) `static`
	* [xmlEncode(s)](#xmlEncode-s-method) `static`
	* [toArray(obj)](#toArray-obj-method) `static`
	* [inArray(needle, array)](#inArray-needlearray-method) `static`
	* [addI18n(pack)](#addI18n-pack-method) `static`
	* [translate(str)](#translate-str-method) `static`
	* [isEmptyObj(obj)](#isEmptyObj-obj-method) `static`
	* [hasClass(obj, name)](#hasClass-objname-method) `static`
	* [addClass(obj, name)](#addClass-objname-method) `static`
	* [removeClass(obj, name)](#removeClass-objname-method) `static`
	* [getStyle(obj, name)](#getStyle-objname-method) `static`
	* [addEvent(obj, name, callback, (optional))](#addEvent-objnamecallbackoptional-method) `static`
	* [removeEvent(obj, name, (optional))](#removeEvent-objnameoptional-method) `static`
	* [removeAllEvents(obj, (optional))](#removeAllEvents-objoptional-method) `static`
	* [cleanName(s)](#cleanName-s-method) `static`
	* [buildUrl(url, items)](#buildUrl-urlitems-method) `static`
	* [formatSize(size)](#formatSize-size-method) `static`
	* [parseSize(size)](#parseSize-size-method) `static`
	* [predictRuntime(config, [runtimes])](#predictRuntime-configruntimes-method) `static`
	* [addFileFilter(name, cb)](#addFileFilter-namecb-method) `static`

<a name="methods" />
## Methods

<a name="get-id-method" />
### [get(id)](/moxiecode/plupload/blob/master/src/plupload.js#L294 "Defined at: src/plupload.js:294") 

Get array of DOM Elements by their ids.

__Arguments__

* **id** `String`  
Identifier of the DOM Element

<a name="each-objcallback-method" />
### [each(obj, callback)](/moxiecode/plupload/blob/master/src/plupload.js#L320 "Defined at: src/plupload.js:320") `static`

Executes the callback function for each item in array/object. If you return false in the
callback it will break the loop.

__Arguments__

* **obj** `Object`  
Object to iterate.
* **callback** `Function`  
Callback function to execute for each item.

<a name="getPos-noderoot-method" />
### [getPos(node, root)](/moxiecode/plupload/blob/master/src/plupload.js#L331 "Defined at: src/plupload.js:331") `static`

Returns the absolute x, y position of an Element. The position will be returned in a object with x, y fields.

__Arguments__

* **node** `Element`  
HTML element or element id to get x, y position from.
* **root** `Element`  
Optional root element to stop calculations at.

<a name="getSize-node-method" />
### [getSize(node)](/moxiecode/plupload/blob/master/src/plupload.js#L342 "Defined at: src/plupload.js:342") `static`

Returns the size of the specified node in pixels.

__Arguments__

* **node** `Node`  
Node to get the size of.

<a name="xmlEncode-s-method" />
### [xmlEncode(s)](/moxiecode/plupload/blob/master/src/plupload.js#L352 "Defined at: src/plupload.js:352") `static`

Encodes the specified string.

__Arguments__

* **s** `String`  
String to encode.

<a name="toArray-obj-method" />
### [toArray(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L368 "Defined at: src/plupload.js:368") `static`

Forces anything into an array.

__Arguments__

* **obj** `Object`  
Object with length field.

<a name="inArray-needlearray-method" />
### [inArray(needle, array)](/moxiecode/plupload/blob/master/src/plupload.js#L378 "Defined at: src/plupload.js:378") `static`

Find an element in array and return it's index if present, otherwise return -1.

__Arguments__

* **needle** `Mixed`  
Element to find
* **array** `Array`  


<a name="addI18n-pack-method" />
### [addI18n(pack)](/moxiecode/plupload/blob/master/src/plupload.js#L389 "Defined at: src/plupload.js:389") `static`

Extends the language pack object with new items.

__Arguments__

* **pack** `Object`  
Language pack items to add.

<a name="translate-str-method" />
### [translate(str)](/moxiecode/plupload/blob/master/src/plupload.js#L399 "Defined at: src/plupload.js:399") `static`

Translates the specified string by checking for the english string in the language pack lookup.

__Arguments__

* **str** `String`  
String to look for.

<a name="isEmptyObj-obj-method" />
### [isEmptyObj(obj)](/moxiecode/plupload/blob/master/src/plupload.js#L409 "Defined at: src/plupload.js:409") `static`

Checks if object is empty.

__Arguments__

* **obj** `Object`  
Object to check.

<a name="hasClass-objname-method" />
### [hasClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L419 "Defined at: src/plupload.js:419") `static`

Checks if specified DOM element has specified class.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="addClass-objname-method" />
### [addClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L429 "Defined at: src/plupload.js:429") `static`

Adds specified className to specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="removeClass-objname-method" />
### [removeClass(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L439 "Defined at: src/plupload.js:439") `static`

Removes specified className from specified DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object to add handler to.
* **name** `String`  
Class name

<a name="getStyle-objname-method" />
### [getStyle(obj, name)](/moxiecode/plupload/blob/master/src/plupload.js#L449 "Defined at: src/plupload.js:449") `static`

Returns a given computed style of a DOM element.

__Arguments__

* **obj** `Object`  
DOM element like object.
* **name** `String`  
Style you want to get from the DOM element

<a name="addEvent-objnamecallbackoptional-method" />
### [addEvent(obj, name, callback, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L459 "Defined at: src/plupload.js:459") `static`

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

<a name="removeEvent-objnameoptional-method" />
### [removeEvent(obj, name, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L472 "Defined at: src/plupload.js:472") `static`

Remove event handler from the specified object. If third argument (callback)
is not specified remove all events with the specified name.

__Arguments__

* **obj** `Object`  
DOM element to remove event listener(s) from.
* **name** `String`  
Name of event listener to remove.
* **(optional)** `Function|String`  
might be a callback or unique key to match.

<a name="removeAllEvents-objoptional-method" />
### [removeAllEvents(obj, (optional))](/moxiecode/plupload/blob/master/src/plupload.js#L484 "Defined at: src/plupload.js:484") `static`

Remove all kind of events from the specified object

__Arguments__

* **obj** `Object`  
DOM element to remove event listeners from.
* **(optional)** `String`  
unique key to match, when removing events.

<a name="cleanName-s-method" />
### [cleanName(s)](/moxiecode/plupload/blob/master/src/plupload.js#L494 "Defined at: src/plupload.js:494") `static`

Cleans the specified name from national characters (diacritics). The result will be a name with only a-z, 0-9 and _.

__Arguments__

* **s** `String`  
String to clean up.

<a name="buildUrl-urlitems-method" />
### [buildUrl(url, items)](/moxiecode/plupload/blob/master/src/plupload.js#L529 "Defined at: src/plupload.js:529") `static`

Builds a full url out of a base URL and an object with items to append as query string items.

__Arguments__

* **url** `String`  
Base URL to append query string items to.
* **items** `Object`  
Name/value object to serialize as a querystring.

<a name="formatSize-size-method" />
### [formatSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L552 "Defined at: src/plupload.js:552") `static`

Formats the specified number as a size string for example 1024 becomes 1 KB.

__Arguments__

* **size** `Number`  
Size to format as string.

<a name="parseSize-size-method" />
### [parseSize(size)](/moxiecode/plupload/blob/master/src/plupload.js#L596 "Defined at: src/plupload.js:596") `static`

Parses the specified size string into a byte value. For example 10kb becomes 10240.

__Arguments__

* **size** `String|Number`  
String to parse or number to just pass through.

<a name="predictRuntime-configruntimes-method" />
### [predictRuntime(config, [runtimes])](/moxiecode/plupload/blob/master/src/plupload.js#L607 "Defined at: src/plupload.js:607") `static`

A way to predict what runtime will be choosen in the current environment with the
specified settings.

__Arguments__

* **config** `Object|String`  
Plupload settings to check
* **[runtimes]** `String`  
Comma-separated list of runtimes to check against

<a name="addFileFilter-namecb-method" />
### [addFileFilter(name, cb)](/moxiecode/plupload/blob/master/src/plupload.js#L626 "Defined at: src/plupload.js:626") `static`

Registers a filter that will be executed for each file added to the queue.
If callback returns false, file will not be added.

Callback receives two arguments: a value for the filter as it was specified in settings.filters
and a file to be filtered. Callback is executed in the context of uploader instance.

__Arguments__

* **name** `String`  
Name of the filter by which it can be referenced in settings.filters
* **cb** `String`  
Callback - the actual routine that every added file must pass


