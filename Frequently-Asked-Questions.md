## Table of Contents
* [How do I upload to a page on a different domain/host?](#how-do-i-upload-to-a-page-on-a-different-domain-host)
* [Can I trigger file dialog programmatically?](#can-i-trigger-file-dialog-programmatically)
* [How can I find out what runtime is currently in use in Plupload 2 beta?](#how-can-i-find-out-the-current-runtime-in-use)

<a name="how-do-i-upload-to-a-page-on-a-different-domain-host" />
### How do I upload to a page on a different domain/host?

Different runtimes have different pre-requisites. 

For `html5` you need to send `Access-Control-Allow-Origin` header from the remote server, with the comma-separated list of domains to accept. Something like:

```php
// example in PHP
header("Access-Control-Allow-Origin: *"); // * - stands for all domains
```
You should put this in your server-side handler, before any output. If you are using our bundled `upload.php`, then that's the place to put it. More info about Cross-Origin Resource Sharing (CORS) [here](http://www.html5rocks.com/en/tutorials/cors/#toc-adding-cors-support-to-the-server). Examples for other languages [here](http://enable-cors.org/server.html).

In case of `flash/silverlight` you need to have a [crossdomain.xml](http://kb2.adobe.com/cps/142/tn_14213.html)  here in the document root of your destination server (it should be accessible at: `http://your-domain.com/crossdomain.xml`. Contents like this will allow you to upload from any domain:

```xml
<?xml version="1.0" ?>
<cross-domain-policy>
    <allow-access-from domain="*" />
</cross-domain-policy>
```

<a name="can-i-trigger-file-dialog-programmatically" />
### Can I trigger file dialog programmatically?

It depends on the runtime, but the short answer is - _no_, since it is not possible to achieve consistent behavior across the runtimes for this feature anyway. Specifically it is about Flash and Silverlight shims, that allow opening of browse dialog only as a reaction to an event of some kind - mouse click or key press. This is security constraint.

> In Flash Player 10 and Flash Player 9 Update 5, you can only call this method successfully in response to a user event (for example, in an event handler for a mouse click or keypress event). Otherwise, calling this method results in Flash Player throwing an Error exception.
[Adobe Livedocs - FileReference.browse()](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/net/FileReference.html#browse\(\)) 


<a name="how-can-i-find-out-the-current-runtime-in-use" />
### How can I find out what runtime is currently in use in Plupload 2 beta?

Plupload 2 is not strictly attached to a single runtime anymore. File picker might be `flash` and drop zone `html5`, at the same time. Not that we make a particular use of this at the moment, but it is potentially possible, so providing specific runtime as uploader's property wouldn't be correct. However every UI component, be it file picker or drop zone is wrapped into a container that usually has unique id of the following format: `flash_17nclds0r1j4j5gva0th18rnp3_container`. E.g.:

```html
<div id="flash_17nclds0r1j4j5gva0th18rnp3_container" class="moxie-shim moxie-shim-flash" ... >
	<object id="flash_17nclds0r1j4j5gva0th18rnp3" ...>...</object>
</div>
```

So the prefix in the beginning of id always shows what the runtime for the component is. Notice the class of `moxie-shim-flash` as well. Hope that helps.