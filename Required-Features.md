Plupload is multi-runtime file uploader. Keyword here is - _multi-runtime_. Which means that if one runtime fails to initialize, it will try another. The problem is that runtimes are not equally backed up with the same features. Flash for example has severe problems with chunking and accessing raw file data in general. Also it cannot trigger file dialog programmatically (just like Silverlight). Additionally, Flash and Silverlight can operate in two modes and the actual set of capabilities depends on the mode that they've been initialized into. HTML4 is the most crippled of all - it can't chunk, it can't resize the images, it can't upload binary streams, it even can't report a progress.

In most cases you do not even need to know about these complexities, but if you are planning something fancy, like extracting ID3v2 tags from MP3 files on client-side or such, you will need a way to tell the Plupload about those capabilities that you'll require, otherwise it might choose a wrong runtime.

Plupload has a number of options that are supported in one runtime, but aren't - in another (see the feature table below). But when you request them in the config, by default, they do not affect the decision-making process in any way (there are exclusions to the rule however). Instead they are considered as _recommendations_, so that if a runtime that is selected in the end _can_ fulfill them, it _will_ fulfill them. Otherwise they will simply be _ignored_. This is done to achieve the ultimate purpose - to upload the file, whatever it takes.

			

| Capability | Description | HTML5 | Flash | Silverlight | HTML4 | 
| ---------- | ----------- | :-----: | :-----: | :-----------: | :-----: |
| **access_binary** | _provide access to raw binary data of the file_ | &#x2714; | &#x2714; <sup>[&#91;1&#93;](#fn_1)</sup> | | &#x2718; |
| **access_image_binary** | _provide access to raw binary data of the image_ |
| display_media | _display binary data as thumbs for example_ |
| do_cors | _make cross-domain requests_ | 
| drag_and_drop | _accept files dragged and dropped from the desktop_ |
| filter_by_extension | _filter files in selection dialog by their extensions_ | 
| resize_image | _resize image_ | 
| report_upload_progress | _periodically report how many bytes were uploaded_ |
| return_response_headers | _provide access to the headers of http response_ |
| return_response_type | _support http response of specific type_ |
| return_status_code | _return http status code of the response_ |
| send_custom_headers | _send custom http header with the request_ |
| select_file | _pick up a files from a dialog_ |
| select_folder | _select a folder from a dialog_ |
| select_multiple | _select multiple files at once from a file dialog_ |
| send_binary_string | _send raw binary data (typically a binary string)_ |
| send_browser_cookies | _send browser cookies with http request_ |
| send_multipart | _send multipart/form-data_ |
| slice_blob | _slice the file or blob_ | 
| stream_upload | _upload file without preloading it to memory_ | 
| summon_file_dialog | _programmatically trigger file dialog_ |
| upload_filesize | _upload file of specific size_ |
| use_http_method | _initiate http request with specific http method_ |

<a name="fn_1" /><sub>1. Has some implications</sub>
			