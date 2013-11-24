Plupload is multi-runtime file uploader. Keyword here is - _multi-runtime_. Which means that if one runtime fails to initialize, it will try another. The problem is that runtimes are not equally backed up with the same features. Flash for example has severe problems with chunking and accessing raw file data in general. Also it cannot trigger file dialog programmatically (just like Silverlight). Additionally, Flash and Silverlight have to operate in two modes and the actual set of capabilities depends on the mode that they've been initialized into. HTML4 is the most crippled of all - it can't chunk, it can't resize the images, it can't upload binary streams, it even can't report a progress.

In most cases you do not even need to know about those complexities, but if you are planning something fancy, like extracting ID3v2 tags from MP3 files on client-side or such, you will need a way to tell the Plupload about those capabilities that you'll require, otherwise it might choose a wrong runtime.

Plupload has a number of options that are supported in one runtime, but aren't - in another (see the feature table below). But when you request them in the config, by default, they do not affect the decision-making process in any way (there are exclusions to the rule however). Instead they are considered as _recommendations_, so that if a runtime that is selected in the end _can_ fulfill them, it _will_ fulfill them. Otherwise they will simply be _ignored_. This is done to achieve the ultimate purpose - to upload the file, whatever it takes.

### Operational Modes

Currently there are two operational modes: _browser_ and _client_. HTML runtimes (_HTML5_ and _HTML4_) operate in _browser_ mode only, so additional mode is only for third party shims - _Flash_ and _Silverlight_.
			
The whole necessity of introducing additional operational mode arose from the fact that features may be or may not be supported, depending on the way you initialize the runtime. In the table

<table>
  <thead>
    <tr>
      <th width="174" colspan="2"><h2>Supported Features</h2></th>
      <th width="56"><img src="https://raw.github.com/wiki/moxiecode/plupload/Required%20Features/html5.png" title="html5" /></th>
      <th colspan="2"><img src="https://raw.github.com/wiki/moxiecode/plupload/Required%20Features/flash.png" title="flash" /></th>
      <th colspan="2"><img src="https://raw.github.com/wiki/moxiecode/plupload/Required%20Features/silverlight.png" title="silverlight" /></th>
      <th width="50"><img src="https://raw.github.com/wiki/moxiecode/plupload/Required%20Features/html4.png" title="html4" /></th>
    </tr>
  </thead>
  <tbody>
    
    <tr>
      <th>Capability</th>
      <th>Description</th>
      <td><sup>browser</sup></td>
      <td><sup>browser</sup></td>
      <td>&nbsp;<sup>client</sup>&nbsp;</td>
      <td><sup>browser</sup></td>
      <td>&nbsp;<sup>client</sup>&nbsp;</td>
      <td><sup>browser</sup></td>
    </tr>
    <tr>
      <td>
        <strong>
          access_binary
        </strong>
      </td>
      <td>
        <em>
          provide access to raw binary data of the file
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_1">[1]</a></sup></td>
      <td>✘</td>
      <td>✔</td>
      <td>✔</td>
      <td>✔ <sup><a href="#wiki-fn_8">[8]</a></sup></td>
    </tr>
    <tr>
      <td>
        <strong>
          access_image_binary
        </strong>
      </td>
      <td>
        <em>
          provide access to raw binary data of the image
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_1">[1]</a></sup></td>
      <td>✘</td>
      <td>✔</td>
      <td>✔</td>
      <td>✔ <sup><a href="#wiki-fn_8">[8]</a></sup></td>
    </tr>
    <tr>
      <td>
        <strong>
          display_media
        </strong>
      </td>
      <td>
        <em>
          display binary data as thumbs for example
        </em>
      </td>
      <td>
        ✔</td>
      <td>✔
      </td>
      <td>✔</td>
      <td>✔</td>
      <td>✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_8">[8]</a></sup></td>
    </tr>
    <tr>
      <td>
        <strong>
          do_cors
        </strong>
      </td>
      <td>
        <em>
          make cross-domain requests
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔</td>
      <td>✔</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          drag_and_drop
        </strong>
      </td>
      <td>
        <em>
          accept files dragged and dropped from the desktop
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✘
      </td>
      <td>✘</td>
      <td>
        ✘</td>
      <td>✘</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          filter_by_extension
        </strong>
      </td>
      <td>
        <em>
          filter files in selection dialog by their extensions
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔</td>
      <td>✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_7">[7]</a></sup></td>
    </tr>
    <tr>
      <td>
        <strong>
          resize_image
        </strong>
      </td>
      <td>
        <em>
          resize image
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_1">[1]</a></sup></td>
      <td>✘</td>
      <td>
        ✔</td>
      <td>✔</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          report_upload_progress
        </strong>
      </td>
      <td>
        <em>
          periodically report how many bytes were uploaded
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_2">[2]</a></sup></td>
      <td>✔</td>
      <td>
        ✔</td>
      <td>✔</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          return_response_headers
        </strong>
      </td>
      <td>
        <em>
          provide access to the headers of http response
        </em>
      </td>
      <td>
        ✔</td>
      <td>✘</td>
      <td>✘</td>
      <td>✘</td>
      <td>✔</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          return_response_type
        </strong>
      </td>
      <td>
        <em>
          support http response of specific type
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔</td>
      <td>✔ <sup><a href="#wiki-fn_9">[9]</a></sup></td>
      <td>
        ✔</td>
      <td>✔</td>
      <td>
        ✔</td>
    </tr>
    <tr>
      <td>
        <strong>
          return_status_code
        </strong>
      </td>
      <td>
        <em>
          return http status code of the response
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔</td>
      <td>✔ <sup><a href="#wiki-fn_10">[10]</a></sup></td>
      <td>
        ✔ <sup><a href="#wiki-fn_10">[10]</a></sup></td>
      <td>✔</td>
      <td>
        ✔</td>
    </tr>
    <tr>
      <td>
        <strong>
          send_custom_headers
        </strong>
      </td>
      <td>
        <em>
          send custom http header with the request
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔
      </td>
      <td>✘</td>
      <td>✘</td>
      <td>✔</td>
      <td>
        ✔</td>
    </tr>
    <tr>
      <td>
        <strong>
          select_file
        </strong>
      </td>
      <td>
        <em>
          pick up a files from a dialog
        </em>
      </td>
      <td>
        ✔ <sup><a href="#wiki-fn_3">[3]</a></sup></td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔</td>
    </tr>
    <tr>
      <td>
        <strong>
          select_folder
        </strong>
      </td>
      <td>
        <em>
          select a folder from a dialog
        </em>
      </td>
      <td>
        ✔ <sup><a href="#wiki-fn_3">[4]</a></sup></td>
      <td>
        ✘
      </td>
      <td>✘</td>
      <td>
        ✘
      </td>
      <td>✘</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          select_multiple
        </strong>
      </td>
      <td>
        <em>
          select multiple files at once from a file dialog
        </em>
      </td>
      <td>
        ✔ <sup><a href="#wiki-fn_4">[5]</a></sup></td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          send_binary_string
        </strong>
      </td>
      <td>
        <em>
          send raw binary data (typically a binary string)
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_1">[1]</a></sup></td>
      <td>✘</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          send_browser_cookies
        </strong>
      </td>
      <td>
        <em>
          send browser cookies with http request
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔
      </td>
      <td>✘</td>
      <td>
        ✔
      </td>
      <td>✘</td>
      <td>
        ✔</td>
    </tr>
    <tr>
      <td>
        <strong>
          send_multipart
        </strong>
      </td>
      <td>
        <em>
          send multipart/form-data
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔</td>
    </tr>
    <tr>
      <td>
        <strong>
          slice_blob
        </strong>
      </td>
      <td>
        <em>
          slice the file or blob
        </em>
      </td>
      <td>
        ✔ <sup><a href="#wiki-fn_7">[7]</a></sup></td>
      <td>
        ✔ <sup><a href="#wiki-fn_1">[1]</a></sup></td>
      <td>✘</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✘</td>
    </tr>
    <tr>
      <td>
        <strong>
          stream_upload
        </strong>
      </td>
      <td>
        <em>
          upload file without preloading it to memory
        </em>
      </td>
      <td>
        ✔</td>
      <td>✘</td>
      <td>✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔</td>
    </tr>
    <tr>
      <td>
        <strong>
          summon_file_dialog
        </strong>
      </td>
      <td>
        <em>
          programmatically trigger file dialog
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✘
      </td>
      <td>✘</td>
      <td>
        ✘
      </td>
      <td>✘</td>
      <td>
        ✔ <sup><a href="#wiki-fn_6">[6]</a></sup></td>
    </tr>
    <tr>
      <td>
        <strong>
          upload_filesize
        </strong>
      </td>
      <td>
        <em>
          upload file of specific size
        </em>
      </td>
      <td>
        ✔</td>
      <td>
        ✔ <sup><a href="#wiki-fn_1">[1]</a></sup></td>
      <td>✔</td>
      <td>
        ✔
      </td>
      <td>✔</td>
      <td>
        ✔</td>
    </tr>
  </tbody>
</table>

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
| **upload_filesize** | &#x2714; <sup>[&#91;3&#93;](#fn_fl_3 "for files smaller than 200mb")</sup> | &#x2714; |

<a name="fn_fl_1" /><sub>1. We interpolate the progress feedback from the time it took the previous file to upload.</sub>   
<a name="fn_fl_2" /><sub>2. Only _200_ and _404_.</sub>  
<a name="fn_fl_3" /><sub>3. This is probably the only real drawback (but - huge!) of _browser_ mode in Flash. Since the whole file must be loaded in memory first, it is not really applicable for files bigger than 200mb.</sub>  