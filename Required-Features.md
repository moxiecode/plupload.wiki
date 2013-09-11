Plupload is multi-runtime file uploader. Keyword here is - _multi-runtime_. Which means that if one runtime fails to initialize, it will try another. The problem is that runtimes are not equally backed up with the same features. Flash for example has severe problems with chunking and accessing raw file data in general. Also it cannot trigger file dialog programmatically (just like Silverlight). Additionally, Flash and Silverlight can operate in two modes and the actual set of capabilities depends on the mode that they've been initialized into. HTML4 is the most crippled of all, it can't chunk, it can't resize the images, it can't upload binary streams, it even can't report a progress.

In most cases you do not even need to know about these complexities, but if you are planning something fancy, like extracting ID3v2 tags from MP3 files on client-side or such, you will need a way to tell the Plupload about those capabilities that you'll require, otherwise it might choose the wrong runtime.

Plupload has a number of options that are supported in one runtime, but aren't - in another (see the feature table below). But when you request them in the config, by default, they do not affect the decision-making process in any way (there are exclusions to the rule however). Instead they are considered as _recommendations_, so that if a runtime that is selected in the end _can_ fulfill them, it _will_ fulfill them. Otherwise they will simply be _ignored_. This is done to achieve the ultimate purpose - to upload the file, whatever it takes.

| Capability | Header | Right  |
| ------ | ------ | -----: |
|  Cell  |  Cell  |   $10  |
|  Cell  |  Cell  |   $20  |

