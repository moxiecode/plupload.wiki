Plupload is multi-runtime file uploader. Keyword here is - _multi-runtime_. Which means that if one runtime fails to initialize, it will try another. The problem is that runtimes are not equally backed up with the same features. Flash for example has severe problems with chunking and accessing raw file data in general. Also it cannot trigger file dialog programmatically (just like Silverlight). Additionally, Flash and Silverlight can operate in two modes and the actual set of capabilities depends on the mode that they've been initialized into. HTML4 is the most crippled of all, it can't chunk, it can't resize the images, it can't upload binary streams, it even can't report a progress.

In most cases you do not even need to know about these complexities, but if you are planning something fancy, like extracting ID3v2 tags from MP3 files on client-side or such, you will need a way to tell the Plupload about those capabilities that you'll require, otherwise it might choose the wrong runtime.

Plupload has a number of options that are supported in one runtime, but aren't - in another (see the feature table below). But when you request them in the config, by default, they do not affect the decision-making process in any way (there are exclusions to the rule however). Instead they are considered as _recommendations_, so that if a runtime that is selected in the end _can_ fulfill them, it _will_ fulfill them. Otherwise they will simply be _ignored_. This is done to achieve the ultimate purpose - to upload the file, whatever it takes.

			

| Capability | Description | HTML5 | Flash | Silverlight | HTML4 | 
| ---------- | ----------- | ----- | ----- | ----------- | ----- |
| access_binary | provide access to raw binary data of the file |
| access_image_binary | provide access to raw binary data of the image (image extension is optional) |
| display_media | display binary data as thumbs for example |
| do_cors | make cross-domain requests | 
| drag_and_drop | accept files dragged and dropped from the desktop |
| filter_by_extension | filter files in selection dialog by their extensions | 
| resize_image | resize image (and manipulate it raw data of any file in general) | 
| report_upload_progress | periodically report how many bytes of total in the file were uploaded (loaded) |
| return_response_headers | provide access to the headers of http response |
| return_response_type | support http response of specific type |
| return_status_code | return http status code of the response |
| send_custom_headers | send custom http header with the request |
| select_file | pick up a files from a dialog |
| select_folder | select a folder from a dialog |
| select_multiple | select multiple files at once from a file dialog |
| send_binary_string | send raw binary data (typically a binary string) |
| send_browser_cookies | send browser cookies with http request |
| send_multipart | send multipart/form-data |
| slice_blob | slice the file or blob | 
| stream_upload | upload file without preloading it to memory | 
| summon_file_dialog | programmatically trigger file dialog |
| upload_filesize | upload file of specific size |
| use_http_method | initiate http request with specific http method |


			