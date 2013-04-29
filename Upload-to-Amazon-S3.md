Being able to upload files to Amazon S3, especially in HTML5, has been a goal for quite some time and while it was somehow possible in Flash and Silverlight, HTML5 was out of the game. Amazon S3 simply refused to send `Access-Control-Allow-Origin` header - that single miraculous one that makes AJAX requests to suddenly reach the server across domains. Finally, after [continuous lament from users](https://forums.aws.amazon.com/thread.jspa?threadID=34281&start=0&tstart=0), with bleeding shouts like: "Two and a half year later, still no cigar?.." - Amazon made it happen. 

So now it's possible. 

## Table of Contents
* [Disclaimer](#disclaimer)
* [Preface](#preface)
* [Prepare Server-side (S3)](#prepare-server-side)
  * ... [for HTML5 runtime](#for-html5-runtime)
  * ... [for Flash runtime](#for-flash-runtime)
  * ... [for Silverlight runtime](#for-silverlight-runtime)
* [Prepare Client-side](#prepare-client-side)
  * [Generate Policy](#generate-policy)
  * [Generate Signature](#generate-signature)
  * [Configuring Plupload](#configure-plupload)
  * [Putting it all together](#putting-together)

<a name="disclaimer" />
## Disclaimer

* We assume that you already have active S3 account.
* We describe the most generic scenario. Feel free to customize it to your needs.
* This is a working draft. Suggestions are welcome.
  
<a name="preface" />
## Preface

Do not expect it to just work. It is definitely achievable, but still requires some effort (not that much though). Each runtime has it's own specifics and requirements. Flash and Silverlight are similar in some sense and in general can share exactly the same configuration, both server- and client-side. But again - there's an option.

<a name="prepare-server-side" />
## Prepare server-side (S3)

First, you need to create a bucket and [make it accessible](http://docs.aws.amazon.com/AmazonS3/latest/UG/EditingBucketPermissions.html). We simply grant `Upload/Delete` permissions to `Everyone`. 

![edit bucket permissions](http://docs.aws.amazon.com/AmazonS3/latest/UG/images/BucketProperties_Permissions-700w.png)

And done. 

Next step.

<a name="for-html5-runtime" />
### ... for HTML5 runtime

In the same `Permissions` section there is an option to `Add CORS Configuration` (if you do not know what the CORS is - HTML5 Rocks has an [excellent write-up about it](http://www.html5rocks.com/en/tutorials/cors/)):

![Add CORS Configuration](http://docs.aws.amazon.com/AmazonS3/latest/UG/images/BucketProperties_PermissionsCORS.png)

As always [there are some options](http://docs.aws.amazon.com/AmazonS3/latest/dev/cors.html), but we will use the most generic configuration to make sure that S3 bucket is indeed compatible with our HTML5 upload:

```xml
<CORSConfiguration>
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedHeader>*</AllowedHeader>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <MaxAgeSeconds>3000</MaxAgeSeconds>
    </CORSRule>
</CORSConfiguration>
```
What we say here is that we allow cross-domain access from any domain, using requests with any headers, via GET or POST. [Preflight requests](http://www.html5rocks.com/en/tutorials/cors/#toc-handling-a-not-so-simple-request) will be cached for 3000 secs.

<a name="for-flash-runtime" />
### ... for Flash runtime

To support cross-origin requests, Flash requires `crossdomain.xml` - special policy file at the root of your bucket with such content for example:

```xml
<?xml version="1.0"?>
<!DOCTYPE cross-domain-policy SYSTEM
"http://www.macromedia.com/xml/dtds/cross-domain-policy.dtd">
<cross-domain-policy>
  <allow-access-from domain="*" secure="false" />
</cross-domain-policy>
```

Again, we simply allow all domains here. You might want to restrict this to specific ones only. Also notice an attribute `secure="false"` - it will make your bucket accessible via HTTPS. If you want to allow only secured connections, then set this attribute to `true`.

Finally, **do not forget** to make `crossdomain.xml` public - files do not automatically inherit bucket permissions and you have to do it manually.

<a name="for-silverlight-runtime" />
### ... for Silverlight runtime

In fact you can stop here and do nothing else for Silverlight. Although Silverlight uses it's own Security Policy File - `clientaccesspolicy.xml`, which has slightly different format, for **the most generic case** (when all domains are allowed) it can fallback to `crossdomain.xml`. So it will basically make a request for `clientaccesspolicy.xml` and if it's not there it will request `crossdomain.xml` and try to use it.

But if you do not like that single `404 Not Found` in your network log, or you would like to allow only specific domains, rather than giving access to everyone, than you have to provide an actual `clientaccesspolicy.xml` file. Here is how typical policy file will look like:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<access-policy>
  <cross-domain-access>
    <policy>
      <allow-from http-request-headers="*">
        <domain uri="*"/>
      </allow-from>
      <grant-to>
        <resource path="/" include-subpaths="true"/>
      </grant-to>
    </policy>
  </cross-domain-access>
</access-policy>
```

You can familiarize yourself with the peculiarities of the process [here](http://msdn.microsoft.com/en-us/library/cc645032(v=vs.95).aspx). 

<a name="prepare-client-side" />
## Prepare Client-side

To begin with, you require **Access Key ID** and **Secret Access Key** to encrypt and sign your request. You can generate both under _Security Credentials_ section of your AWS account.

<a name="generate-policy" />
### Generate Policy

In order to upload successfully to S3 you need to accompany each request with special Base64 encoded document - policy, or basically a set of rules your request should conform, if you don't - Amazon will reject it and respond with `403 Forbidden`. Additionally you need to sign your request with encrypted signature (more on this [below](#generate-signature)).

While we can generate the policy (and signature) on client-side, this obviously ruins whole point of encryption, since all of your keys and secrets will inevitably get exposed to anyone interested. Therefore we need to do it on server-side, during page construction and simply inject already encrypted values into the Plupload configuration. 

Here is how we do it in PHP (there is little [Sinatra one-file-app](https://github.com/jbourassa/plupload-s3) that illustrates the same approach in Ruby):

```php
<?php 
// important variables that will be used throughout this example
$bucket = 'BUCKET';

// these can be found on your Account page, under Security Credentials > Access Keys
$accessKeyId = 'ACCESS_KEY_ID';
$secret = 'SECRET_ACCESS_KEY';

$policy = base64_encode(json_encode(array(
	// ISO 8601 - date('c'); generates uncompatible date, so better do it manually
	'expiration' => date('Y-m-d\TH:i:s.000\Z', strtotime('+1 day')),  
	'conditions' => array(
		array('bucket' => $bucket),
		array('acl' => 'public-read'),
		array('starts-with', '$key', ''),
		array('starts-with', '$Content-Type', ''), // accept all files
		// Plupload internally adds name field, so we need to mention it here
		array('starts-with', '$name', ''), 	
		// One more field to take into account: Filename - gets silently sent by FileReference.upload() in Flash
		// http://docs.amazonwebservices.com/AmazonS3/latest/dev/HTTPPOSTFlash.html
		array('starts-with', '$Filename', ''), 
	)
)));
```

As you see the Policy is simply Base64 encoded JSON document.Additional details [here](http://docs.aws.amazon.com/AmazonS3/latest/dev/HTTPPOSTExamples.html).

<a name="generate-signature" />
### Generate Signature

In addition to sending Policy you must sign your request with [HMAC-SHA1 encrypted](http://www.ietf.org/rfc/rfc2104.txt) and Base64 encoded [signature](http://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAuthentication.html#ConstructingTheAuthenticationHeader).

Quote from Amazon S3 documentation:

> The algorithm takes as input two byte-strings: a key and a message. For Amazon S3 Request authentication, use your AWS Secret Access Key (YourSecretAccessKeyID) as the key, and the UTF-8 encoding of the StringToSign as the message. The output of HMAC-SHA1 is also a byte string, called the digest. The Signature request parameter is constructed by Base64 encoding this digest.

Example in PHP:

```php
<?php
$signature = base64_encode(hash_hmac('sha1', $policy, $secret, true));
```

More details here: [Signing and Authenticating REST Requests](http://docs.aws.amazon.com/AmazonS3/latest/dev/RESTAuthentication.html)

## Configuring Plupload

```javascript
{
	// General settings
	runtimes : 'html5,flash,silverlight',

        flash_swf_url : '../../src/moxie/bin/flash/Moxie.swf',
	silverlight_xap_url : '../../src/moxie/bin/silverlight/Moxie.xap',

	// S3 specific settings
	url : "https://<?php echo $bucket; ?>.s3.amazonaws.com:443/",

	multipart_params: {
		'key': '${filename}', // use filename as a key
		'Filename': '${filename}', // adding this to keep consistency across the runtimes
		'acl': 'public-read',
		'Content-Type': '',
		'AWSAccessKeyId' : '<?php echo $accessKeyId; ?>',		
		'policy': '<?php echo $policy; ?>',
		'signature': '<?php echo $signature; ?>'
	}
}
```
<a name="putting-together" />
## Putting it all together

There is also [example in Ruby](https://github.com/jbourassa/plupload-s3) that illustrates the same approach in Ruby.

```php
<?php 
// important variables that will be used throughout this example
$bucket = 'BUCKET';

// these can be found on your Account page, under Security Credentials > Access Keys
$accessKeyId = 'ACCESS_KEY_ID';
$secret = 'SECRET_ACCESS_KEY';

$policy = base64_encode(json_encode(array(
	// ISO 8601 - date('c'); generates uncompatible date, so better do it manually
	'expiration' => date('Y-m-d\TH:i:s.000\Z', strtotime('+1 day')),  
	'conditions' => array(
		array('bucket' => $bucket),
		array('acl' => 'public-read'),
		array('starts-with', '$key', ''),
		array('starts-with', '$Content-Type', ''), // accept all files
		// Plupload internally adds name field, so we need to mention it here
		array('starts-with', '$name', ''), 	
		// One more field to take into account: Filename - gets silently sent by FileReference.upload() in Flash
		// http://docs.amazonwebservices.com/AmazonS3/latest/dev/HTTPPOSTFlash.html
		array('starts-with', '$Filename', ''), 
	)
)));

// sign the request
$signature = base64_encode(hash_hmac('sha1', $policy, $secret, true));

?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" dir="ltr">
<head>
<meta http-equiv="content-type" content="text/html; charset=UTF-8"/>

<title>Plupload to Amazon S3 Example</title>

<link rel="stylesheet" href="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8.9/themes/base/jquery-ui.css" type="text/css" />
<link rel="stylesheet" href="../../src/jquery.ui.plupload/css/jquery.ui.plupload.css" type="text/css" />

<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.9.0/jquery.min.js"></script>
<script src="//ajax.googleapis.com/ajax/libs/jqueryui/1.10.2/jquery-ui.min.js"></script>
<script type="text/javascript" src="../../js/plupload.full.min.js"></script>
<script type="text/javascript" src="../../src/jquery.ui.plupload/jquery.ui.plupload.js"></script>

</head>
<body>

<h1>Plupload to Amazon S3 Example</h1>

<div id="uploader">
    <p>Your browser doesn't have Flash, Silverlight or HTML5 support.</p>
</div>

<script type="text/javascript">
$(function() {
	$("#uploader").plupload({
		runtimes : 'html5,flash,silverlight',
		url : 'https://<?php echo $bucket; ?>.s3.amazonaws.com/',

                flash_swf_url : '../../src/moxie/bin/flash/Moxie.swf',
	        silverlight_xap_url : '../../src/moxie/bin/silverlight/Moxie.xap',
		
		multipart_params: {
			'key': '${filename}', // use filename as a key
			'Filename': '${filename}', // adding this to keep consistency across the runtimes
			'acl': 'public-read',
			'Content-Type': 'image/jpeg',
			'success_action_status': '201',
			'AWSAccessKeyId' : '<?php echo $accessKeyId; ?>',		
			'policy': '<?php echo $policy; ?>',
			'signature': '<?php echo $signature; ?>'
		}
	});
});
</script>

</body>
</html>
```