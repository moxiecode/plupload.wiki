The latest build is always available in [Plupload 2 Beta Download](http://plupload.com/download.php) section from the [Plupload](http://plupload.com/) site.

Let's start with `plupload.full.min.js` - you can find it in `js/` folder, along with other compilations of the same code base and Flash or Silverlight shims (we will talk about them later). By the way, for the sake of simplicity we assume that you copy the Core API doesn't depend on jQuery or any other framework, so it can be used as it is. Simply include `plupload.full.min.js` in the `head` tag (for simplicity) of your html document (see an example below) and proceed to the next step.

Now we need a couple of DOM elements to turn into the main functional components of any file uploader - Browse button, Upload button and the File Queue:

```html
<div id="filelist"></div>
<br />

<div id="container">
    <a id="browse" href="javascript:;">[Browse...]</a> 
    <a id="start-upload" href="javascript:;">[Start Upload]</a>
</div>
```

Let's bring these to life now.

First we instantiate Plupload Uploader:

```html
<script type="text/javascript">
var uploader = new plupload.Uploader({
	browse_button: 'browse', 
	url: 'upload.php'
});
</script>
```

Usually your configuration object will be larger, but for now this is all we need - browse button and url of the server-side upload handler, that will accept the files, do some security checks on them and move to a destination directory (here we mean it to be `upload.php`). Let's do a couple of things right away - create a folder `uploads/` (having write permissions of course) where we will move our uploaded files and `upload.php` that will do just that. You might not be using PHP of course, but the main logic is very simple and easily portable to any other server-side technology.