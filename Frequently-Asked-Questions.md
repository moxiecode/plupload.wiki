<a name="can-i-trigger-file-dialog-programmatically" />
### Can I trigger file dialog programmatically?

It depends on the runtime, but the short answer is - _no_, since it is not possible to achieve consistent behavior across the runtimes for this feature anyway. Specifically it is about Flash and Silverlight shims, that allow opening of browse dialog only as a reaction to an event of some kind - mouse click or key press. This is security constraint.

> In Flash Player 10 and Flash Player 9 Update 5, you can only call this method successfully in response to a user event (for example, in an event handler for a mouse click or keypress event). Otherwise, calling this method results in Flash Player throwing an Error exception.
[Adobe Livedocs - FileReference.browse()](http://help.adobe.com/en_US/FlashPlatform/reference/actionscript/3/flash/net/FileReference.html#browse\(\)) 


<a name="how-can-i-find-out-the-current-runtime-in-use" />
### Recently I've switched to Plupload 2 beta and I'm missing the property uploader.runtime. How can I find out the current runtime in use?

Plupload 2 is not strictly attached to a single runtime anymore. File picker might be `flash` and drop zone `html5`, at the same time. Not that we make a particular use of this at the moment, but it is potentially possible, so providing specific runtime as uploader's property wouldn't be correct. However every UI component, be it file picker or drop zone is wrapped into a container that usually has unique id of the following format: `flash_17nclds0r1j4j5gva0th18rnp3_container`. E.g.:

```html
<div id="flash_17nclds0r1j4j5gva0th18rnp3_container" class="moxie-shim moxie-shim-flash" ... >
	<object id="flash_17nclds0r1j4j5gva0th18rnp3" ...>...</object>
</div>
```

So the prefix in the beginning of id always shows what the runtime for the component is. Notice the class of `moxie-shim-flash` as well. Hope that helps.