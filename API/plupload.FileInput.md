_**Important!** This page is auto-generated from the comments in the source files. All changes will be overwritten! If you are looking to contribute, modify the comment in the corresponding source file instead._

### Table of Contents
* [Constructor](#Constructor-method)

## Constructor
<a name="Constructor-method" />
### [plupload/FileInput(options)](/moxiecode/plupload/blob/master/src/plupload.js#L660 "Defined at: src/plupload.js:660") 

Provides a convenient way to create cross-browser file-picker. Generates file selection dialog on click,
converts selected files to _File_ objects, to be used in conjunction with _Image_, preloaded in memory
with _FileReader_ or uploaded to a server through _XMLHttpRequest_.

__Arguments__

* **options** `Object|String|DOMElement`  
If options is string or node, argument is considered as _browse\_button_.
* **browse_button** `String|DOMElement`  
DOM Element to turn into file picker.
* **[accept]** `Array`  
Array of mime types to accept. By default accepts all.
* **[file='file']** `String`  
Name of the file field (not the filename).
* **[multiple=false]** `Boolean`  
Enable selection of multiple files.
* **[directory=false]** `Boolean`  
Turn file input into the folder input (cannot be both at the same time).
* **[container]** `String|DOMElement`  
DOM Element to use as a container for file-picker. Defaults to parentNode 
	for _browse\_button_.
* **[required_caps]** `Object|String`  
Set of required capabilities, that chosen runtime must support.

