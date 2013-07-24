Having a working and publicly available code sample might be immensely helpful in troubleshooting and debugging even the most peculiar and picky cases. We do not have our own playground for Plupload currently (although TinyMCE for example has [one](http://fiddle.tinymce.com/)), so we use the [jsFiddle](jsFiddle.net) directly, which is very handy. Especially with our CDN-ready compilations of the shims: [Moxie.cdn.swf](https://github.com/moxiecode/moxie/tree/master/bin/flash) and [Moxie.cdn.xap](https://github.com/moxiecode/moxie/tree/master/bin/silverlight), that can be requested over domains (in our case directly from GitHub).

In general [jsFiddle](jsFiddle.net) is quite intuitive by itself, however there are some small stumbling points that might not be directly obvious, so I will explain them here.

_Notice:_ If you are new to [jsFiddle](jsFiddle.net) and for some reason looking at their interface get confused (which I cannot believe of course), be sure to check their [intro](http://doc.jsfiddle.net/basic/introduction.html). And the whole thing should become plain and easy.

In brief, there are four panes - html, css, javascript (these are editable) and the result pane, which combines former three into an actual output. It is not required to populate them all - in majority of cases supplying only html and javascript would be enough. However for Plupload related code snippets to actually work, we need to include Plupload scripts. It can be done under _External Resources_ section on the left:

For simplicity we include compiled scripts directly from GitHub, however there is an important point to take into account - you can't simply supply a _raw_ url of the script (or stylesheet), 'cause GitHub serves them as `text/plain` and this effectively makes them unusable for jsFiddle. You need to take a _raw_ url and delete a dot between _raw_ and _github_, e.g. turning this:

`https://raw.github.com/moxiecode/plupload/master/js/plupload.full.min.js`

into this:

`https://rawgithub.com/moxiecode/plupload/master/js/plupload.full.min.js`

For now this works. Simply add this modified url as external resource and it will load fine. _However_ remember that **GitHub is not a CDN (Content Delivery Network)**, so do not abuse this feature too much.

All compiled and minified Plupload scripts are available from under `[js/](https://github.com/moxiecode/plupload/tree/master/js)` folder and third party shims (prepared for inclusion from another domain) - from `[bin/](https://github.com/moxiecode/moxie/tree/master/bin)` folder in the [mOxie](https://github.com/moxiecode/moxie) repo.

And one more thing - jQuery Widgets require the jQuery (what a surprise!) and UI Widget additionally depends on jQuery UI. You could probably include the corresponding scripts manually, but fortunately jsFiddle comes with built-in support for a multitude of various frameworks and jQuery/jQuery UI among them of course. Simply select it in _Frameworks & Extensions_ section and check the jQuery UI checkbox below for UI Widget.

That's it.

