Currently Plupload is translated into _30+_ languages. Since in the Core API there is nothing to translate really, except the error messages, translations on big part cover the widgets (UI and Queue). 

We bundle language packs with the Plupload packages - they are available under `js/i18n/` folder. Alternatively you can always download them from the [GitHub](https://github.com/moxiecode/plupload/tree/master/js/i18n). 

To activate the language pack you simply need to include the corresponding js file _after_ the Plupload scripts, e.g.:

```html
...
<script type="text/javascript" src="../../js/plupload.full.min.js"></script>
<script type="text/javascript" src="../../js/jquery.ui.plupload/jquery.ui.plupload.js"></script>

<!-- activate Georgian translation -->
<script type="text/javascript" src="../../js/i18n/ka.js"></script>
...
```
### Contribute

In case you are not satisfied with the quality of translation, or if there's no translation for your language at all, you can contribute to it yourself. We've moved our language management facilities to [Transifex](https://www.transifex.com/projects/p/plupload/). After you have a [Transifex account](https://www.transifex.com/signup/) you can join a translation team for your language or request a new one. All contributions will be automatically included in the next official release.

_**Notice:**_   
We used to accept pull requests with translations in the past, but we've deprecated this approach now. Try [Transifex](https://www.transifex.com/projects/p/plupload/) instead.