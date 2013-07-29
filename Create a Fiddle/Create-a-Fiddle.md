Having a working and publicly available code sample might be immensely helpful in troubleshooting and debugging even the most peculiar and picky cases. We do not have our own playground for Plupload currently (although TinyMCE for example has [one](http://fiddle.tinymce.com/)), so we decided to use [jsFiddle](jsFiddle.net) directly, which is very handy, especially combined with our CDN-ready shims: [Moxie.cdn.swf](https://github.com/moxiecode/moxie/tree/master/bin/flash) and [Moxie.cdn.xap](https://github.com/moxiecode/moxie/tree/master/bin/silverlight), that can be served from other domains (in our case directly from GitHub).

### Table of Contents
* [Take a Shortcut](#shortcut)
* [Enlightening quest through the woods and over the mountains](#quest)

<a name="shortcut" />
### Shortcut

Open one of [our demos](https://github.com/jayarjo/plupload-demos/blob/master/README.md) and modify completely to your needs. You can also save the result under it's own unique url, by clicking the _Save_ button in the menu above.

![Save button](https://raw.github.com/wiki/moxiecode/plupload/Create%20a%20Fiddle/03-save-button.png)

_Notice:_ One complication with jsFiddle is that currently it doesn't respect the order of loading for _External Resources_. In our case it might become a breaking point, since the script for UI Widget should be included _after_ the Plupload. Therefore if the fiddle doesn't load or throws errors to the console, be sure to check the loading order under _External Resources_ section on the left (see [below](#external-resources)).

![Wrong loading order](https://raw.github.com/wiki/moxiecode/plupload/Create%20a%20Fiddle/04-wrong-order.png)

<a name="quest" />
### Quest

In general [jsFiddle](jsFiddle.net) is quite intuitive by itself, however there are some small stumbling points that might not be directly obvious, so I will explain them here.

_Notice:_ If you are new to [jsFiddle](jsFiddle.net) and for some reason get confused when you look at their interface (which I cannot believe of course), be sure to check the [intro](http://doc.jsfiddle.net/basic/introduction.html). And the whole thing will become plain and easy.

<a name="external-resources" />
In brief, there are four panes - html, css, javascript (these are editable) and the result pane, which combines former three into an actual output. It is not required to populate them all - in majority of cases supplying only html and javascript will be enough. However for Plupload related code snippets to actually work, we need to include Plupload scripts. This can be done under _External Resources_ section on the left:

![External Resources](https://raw.github.com/wiki/moxiecode/plupload/Create%20a%20Fiddle/01-external-resources.png)

For simplicity we include compiled scripts directly from GitHub, however there is an important point to take into account - you can't simply supply a _raw_ url of the script (or stylesheet), 'cause GitHub serves them as `text/plain`, which effectively makes them unusable for jsFiddle. 

![Raw button](https://raw.github.com/wiki/moxiecode/plupload/Create%20a%20Fiddle/05-raw-button.png)

You need to take a _raw_ url and delete a dot between _raw_ and _github_, e.g. turning this:

https://raw.github.com/moxiecode/plupload/master/js/plupload.full.min.js

into this:

https://rawgithub.com/moxiecode/plupload/master/js/plupload.full.min.js

For now this works. Simply add the modified url as the external resource and it will load just fine. _However_, remember (!) that **GitHub is not a CDN** (Content Delivery Network), so do not abuse this feature too much.

All the compiled and minified Plupload scripts are available from under [js/](https://github.com/moxiecode/plupload/tree/master/js) folder and third party shims (prepared for inclusion from another domain) - from [bin/](https://github.com/moxiecode/moxie/tree/master/bin) folder inside the [mOxie](https://github.com/moxiecode/moxie) repo.

And one more thing - jQuery Widgets require the jQuery framework (what a surprise!) and UI Widget additionally depends on jQuery UI. You could probably include the corresponding scripts manually, but fortunately jsFiddle comes with built-in support for a multitude of various frameworks and of course jQuery and jQuery UI are among them. Simply choose it from the dropdown in _Frameworks & Extensions_ section and check the jQuery UI checkbox below for UI Widget.

![Frameworks](https://raw.github.com/wiki/moxiecode/plupload/Create%20a%20Fiddle/02-frameworks.png)

Some examples of pre-created fiddles can be found [here](https://github.com/jayarjo/plupload-demos/blob/master/README.md).

That's it.