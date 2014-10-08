### Computer Vision Configuration
Smart camera nodes declare and define a _FireREST&trade; CV_ computer vision service 
via the `cv` JSON object.

### Example
<pre>
{ "FireREST":{"title":"Raspberry Pi FireFUSE","provider":"FireFUSE"},
  "cv":{
    "cve_map":{
      "calc-offset":{
	"firesight": [
	  {"op":"calcOffset", "name":"model", "minval":0.7, "roi":[350,50,100,100],
	    "xtol":32, "ytol":32, "channels":[], "template":"{{saved}}" },
	  {"op":"drawRects", "model":"model", "color":[32,255,32]}
	]
      },
      "locate-part":{
	"firesight": [
	  {"op":"absdiff", "path":"{{saved}}"},
	  {"op":"threshold", "type":"{{type}}", "thresh":"{{thresh}}", "maxval":"{{maxval}}"},
	  {"op":"morph", "ksize":"{{ksize}}", "mop":"{{mop}}", "iterations":"{{iterations}}", "shape":"{{shape}}"},
	  {"op":"minAreaRect", "name":"singleBlob", "min":"{{min}}", "max":"{{max}}", "channel":"{{channel}}"},
	  {"op":"stageImage", "stage":"input"},
	  {"op":"drawRects", "model":"singleBlob", "thickness":"{{thickness}}", "color":"{{color||[255,0,255]}}"}
	]
      }
    },
    "camera_map":{
      "1":{
	"width":800,
	"height":200,
	"profile_map":{
	  "gray":{ "cve_names":[ "calc-offset", "locate-part" ] },
	  "bgr":{ "cve_names":[ "calc-offset", "locate-part" ] }
	}
      }
    }
  }
}
</pre>

### Reference

#### <img height=16px src=wrench.png> `cv`
Maps to the definition of a computer vision service. Example:
<pre>
"cv":{
  "maxfps":1.4,
  "cve_map":{ ... },
  "camera_map":{ ... }
}
</pre>

#### <img height=16px src=wrench.png> `maxfps`
Image acquistion is handled by _raspistill_, the standard Raspberry Pi still camera.
For pick-and-place use cases, it's critical to have up-to-date images so that
we can use vision to coordinate motion. We trigger image capture by sending SIGUSR1
to _raspistill_ to save the image to /dev/firefuse/cv/1/camera.jpg. Empirically,
we have learned that raspistill freezes up when these signals are sent too frequently.
As a result, FireFUSE throttles the number of captures using _maxfps_, which is
"maximum frames per second":

* **maxfps 1.4** Overclock HIGH (Default)
* **maxfps 2.5** Overclock TURBO

<pre>
"cv":{
  "maxfps":1.4,
   ...
}
</pre>

#### <img height=16px src=wrench.png> `cve_map`
Maps to a JSON object whose attributes name and define the [CVEs](CVE) provided by the vision recognition service. 
CVEs can be shared amongst camera profiles, which bind to CVEs by their name. 
There is no limit to the number of CVEs you can define, and it is
best practice to define a CVE for each particular use case (e.g., "calc-offset-feeder-1-tape-1").
Example: <pre>
"cve_map": {
  "calc-offset":{ ... },
  "locate-part":{ ... }
  }
}
</pre>

#### <img height=16px src=wrench.png> _cve_name_ 
Maps to a JSON object that defines the CVE. 
CVE names should be URL friendly. Example:
<pre>
"calc-offset":{
  "firesight": [ ... ]
}
</pre>

#### <img height=16px src=wrench.png> `firesight`
Maps to a JSON array that defines the [FireSight pipeline](https://github.com/firepick1/FireSight). Example:
<pre>
"firesight": [
  {"op":"calcOffset", "name":"model", "minval":0.7, "roi":[350,50,100,100],
    "xtol":32, "ytol":32, "channels":[], "template":"{{saved}}" },
  {"op":"drawRects", "model":"model", "color":[32,255,32]}
]
</pre>

#### <img height=16px src=wrench.png> `camera_map`
Maps to a JSON object whose attributes name and define the camera(s) provided by the vision recognition service. 
Camera names should be URL friendly. Example:
<pre>
"camera_map":{
  "1":{ ... }
}
</pre>

#### <img height=16px src=wrench.png> _camera_name_
Maps to a JSON object that defines a camera by its width, height and profiles. Example:
<pre>
"1":{
  "width":800,
  "height":200,
  "profile_map":{ ... }
}
</pre>

#### <img height=16px src=wrench.png> `height`
Pixel height of camera image
<pre>
"height":200
</pre>

#### <img height=16px src=wrench.png> `width`
Pixel width of camera image
<pre>
"width":800
</pre>

#### <img height=16px src=wrench.png> `profile_map`
Maps to a JSON object whose attributes name and define the profile(s) provided by the camera. Example:
<pre>
"profile_map":{
  "gray":{ "cve_names":[ "calc-offset", "locate-part" ] },
  "bgr":{ "cve_names":[ "calc-offset", "locate-part" ] }
}
</pre>

#### <img height=16px src=wrench.png> _profile_name_
Maps to a JSON object that defines the profile. Profile names should be URL friendly. Example:
<pre>
"gray":{ "cve_names":[ "calc-offset", "locate-part" ] }
</pre>

#### <img height=16px src=wrench.png> `cve_names`
Maps to a JSON array that names the CVEs used in the profile. Example:
<pre>
"cve_names":[ "calc-offset", "locate-part" ] 
</pre>

### See Also
* [[Configure FireREST]]
* [[config.json]]
* [[config.json.cv]]
* [[config.json.FireREST]]
