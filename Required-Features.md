Plupload is multi-runtime file uploader. Keyword here is - _multi-runtime_. Which means that if one runtime fails to initialize, it will try another. The problem is that runtimes are not equally backed up with the same features. Flash for example has severe problems with chunking and accessing raw file data in general. Also it cannot trigger file dialog programmatically (just like Silverlight). Additionally, Flash and Silverlight can operate in two modes and the actual set of capabilities depends on the mode that they've been initialized into. HTML4 is the most crippled of all - it can't chunk, it can't resize the images, it can't upload binary streams, it even can't report a progress.

In most cases you do not even need to know about these complexities, but if you are planning something fancy, like extracting ID3v2 tags from MP3 files on client-side or such, you will need a way to tell the Plupload about those capabilities that you'll require, otherwise it might choose a wrong runtime.

Plupload has a number of options that are supported in one runtime, but aren't - in another (see the feature table below). But when you request them in the config, by default, they do not affect the decision-making process in any way (there are exclusions to the rule however). Instead they are considered as _recommendations_, so that if a runtime that is selected in the end _can_ fulfill them, it _will_ fulfill them. Otherwise they will simply be _ignored_. This is done to achieve the ultimate purpose - to upload the file, whatever it takes.

### Operational Modes

Currently there are two operational modes: _browser_ and _client_. HTML runtimes (_HTML5_ and _HTML4_) operate in _browser_ mode only, so additional mode is only for third party shims - _Flash_ and _Silverlight_.
			
The whole necessity of introducing additional operational mode arose from the fact that features may be or may not be supported, depending on the way you initialize the runtime. In the table


| Capability | Description | HTML5 | Flash | Silverlight | HTML4 | 
| ---------- | ----------- | :-----: | :-----: | :-----------: | :-----: |
| **access_binary** | _provide access to raw binary data of the file_ | &#x2714; | &#x2714; <sup>[&#91;1&#93;](#fn_1)</sup> | &#x2714; | &#x2718; |
| **access_image_binary** | _provide access to raw binary data of the image_ | &#x2714; | &#x2714; <sup>[&#91;1&#93;](#fn_1)</sup> | &#x2714; | &#x2718; |
| **display_media** | _display binary data as thumbs for example_ | &#x2714; | &#x2714; | &#x2714; | &#x2714; <sup>[&#91;2&#93;](#fn_2)</sup> |
| **do_cors** | _make cross-domain requests_ | &#x2714; | &#x2714; | &#x2714; | &#x2718; |
| **drag_and_drop** | _accept files dragged and dropped from the desktop_ | &#x2714; | &#x2718; | &#x2718; | &#x2718; |
| **filter_by_extension** | _filter files in selection dialog by their extensions_ | &#x2714; <sup>[&#91;3&#93;](#fn_3)</sup> | &#x2714; | &#x2714; | &#x2714; <sup>[&#91;3&#93;](#fn_3)</sup> |
| **resize_image** | _resize image_ | &#x2714; | &#x2714; <sup>[&#91;1&#93;](#fn_1)</sup> | &#x2714; | &#x2718; |
| **report_upload_progress** | _periodically report how many bytes were uploaded_ | &#x2714; | &#x2714; <sup>[&#91;6&#93;](#fn_6)</sup> | &#x2714; | &#x2718; |
| **return_response_headers** | _provide access to the headers of http response_ | &#x2714; | &#x2714; <sup>[&#91;1&#93;](#fn_1)</sup> | &#x2714; <sup>[&#91;1&#93;](#fn_1)</sup> | &#x2718; |
| **return_response_type** | _support http response of specific type_ | &#x2714; | &#x2714; <sup>[&#91;7&#93;](#fn_7)</sup> | &#x2714; <sup>[&#91;7&#93;](#fn_7)</sup> | &#x2714; |
| **return_status_code** | _return http status code of the response_ | &#x2714; | &#x2714; <sup>[&#91;4&#93;](#fn_4)</sup> | &#x2714; <sup>[&#91;4&#93;](#fn_4)</sup> | &#x2714; <sup>[&#91;5&#93;](#fn_5)</sup> |
| **send_custom_headers** | _send custom http header with the request_ | &#x2714; | &#x2714; | &#x2714; | &#x2714; |
| **select_file** | _pick up a files from a dialog_ | &#x2714; <sup>[&#91;3&#93;](#fn_3)</sup> | &#x2714; | &#x2714; | &#x2714; |
| **select_folder** | _select a folder from a dialog_ | &#x2714; <sup>[&#91;3&#93;](#fn_3)</sup> | &#x2718; |&#x2718; | &#x2718; |
| **select_multiple** | _select multiple files at once from a file dialog_ | &#x2714; | &#x2714; | &#x2714; | &#x2718; |
| **send_binary_string** | _send raw binary data (typically a binary string)_ | &#x2714; | &#x2714; | &#x2714; | &#x2718; |
| **send_browser_cookies** | _send browser cookies with http request_ | &#x2714; | &#x2714; | &#x2714; | &#x2714; |
| **send_multipart** | _send multipart/form-data_ | &#x2714; | &#x2714; | &#x2714; | &#x2714; |
| **slice_blob** | _slice the file or blob_ | &#x2714; | &#x2714; | &#x2714; | &#x2718; |
| **stream_upload** | _upload file without preloading it to memory_ | &#x2714; | &#x2714; | &#x2714; | &#x2714; |
| **summon_file_dialog** | _programmatically trigger file dialog_ | &#x2714; | &#x2718; | &#x2718; | &#x2714; |
| **upload_filesize** | _upload file of specific size_ | &#x2714; |  &#x2714; <sup>[&#91;8&#93;](#fn_8)</sup> | &#x2714; | &#x2714; |

<a name="fn_1" /><sub>1. Only in _client_ mode.</sub>  
<a name="fn_2" /><sub>2. Only if browser environment has FileReader and support for Canvas node or dataUrl as a source for Image node.</sub>  
<a name="fn_3" /><sub>3. Useful addition to [W3C Spec](http://www.w3.org/wiki/Accept_Attribute_with_File_extensions), although currently implemented only in Chrome.</sub>  
<a name="fn_4" /><sub>4. All status codes available in _client_ mode, _browser_ mode reports only 200 and 404.</sub>  
<a name="fn_5" /><sub>5. Only 200 and 404.</sub>  
<a name="fn_6" /><sub>6. Smooth report available only in _browser_ mode, in _client_ mode it is faked.</sub>  
<a name="fn_7" /><sub>7. In _browser_ mode - _text_, _json_, _document_. In _client_ mode - additionally _blob_.</sub>   
<a name="fn_8" /><sub>8. Direct upload, without preloading in memory is only possible in _client_ mode.</sub>



### Flash
   
| Capability | Browser Mode | Client Mode | 
| ---------- | :----------: | :---------: |
| **access_binary** | &#x2714; | &#x2718; |
| **access_image_binary** | &#x2714; | &#x2718; |
| **resize_image** | &#x2714; | &#x2718; |
| **report_upload_progress** | &#x2714; <sup>[&#91;1&#93;](#fn_fl_1 "we fake it")</sup> | &#x2714; |
| **return_response_headers** | &#x2714; | &#x2718; |
| **return_status_code** |  &#x2714; |  &#x2714; <sup>[&#91;2&#93;](#fn_fl_2 "only 200 and 404")</sup> |
| **send_custom_headers** | &#x2714; | &#x2718; |
| **send_binary_string** |  &#x2714; | &#x2718; |
| **send_browser_cookies** | &#x2714; | &#x2718; |
| **send_multipart** | &#x2714; |  &#x2714; |
| **slice_blob** |  &#x2714; |  &#x2718; |
| **stream_upload** | &#x2718; |  &#x2714; |
| **upload_filesize** | &#x2714; <sup>[&#91;3&#93;](#fn_fl_3 "for files less than 200mb")</sup> | &#x2714; |

<a name="fn_fl_1" /><sub>1. We interpolate the progress feedback from the time it took the previous file to upload.</sub>   
<a name="fn_fl_2" /><sub>2. Only _200_ and _404_.</sub>  
<a name="fn_fl_3" /><sub>3. This is probably the only drawback of _browser_ mode in Flash, although quite _huge_. Because whole file must be preloaded in memory first, this mode is not really applicable for files bigger than 200mb.</sub>  