### Computer Vision Configuration
_FireREST&trade; CV_ computer vision configuration is provided by the `cv` JSON object.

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
If present, the `cv` JSON object indicates that the _FireREST&trade;_ server 
provides a [FireREST/CV](FireREST CV) camera and computer vision service.  Example:
<pre>
"cv":{
  "cve_map":{ ... },
  "camera_map":{ ... }
}
</pre>

#### <img height=16px src=wrench.png> `cve_map`
A JSON object whose attributes name and define the [CVEs] provided by the vision recognition service. 
CVE names should be URL friendly. Example:
<pre>
"cve_map": {
  "calc-offset":{ ... },
  "locate-part":{ ... }
  }
}
</pre>

#### <img height=16px src=wrench.png> _cve_name_ 
A JSON object that defines the CVE. Example:
<pre>
"calc-offset":{
  "firesight": [ ... ]
}
</pre>

#### <img height=16px src=wrench.png> `firesight`
A JSON array that defines the [FireSight pipeline](https://github.com/firepick1/FireSight). Example:
<pre>
"firesight": [
  {"op":"calcOffset", "name":"model", "minval":0.7, "roi":[350,50,100,100],
    "xtol":32, "ytol":32, "channels":[], "template":"{{saved}}" },
  {"op":"drawRects", "model":"model", "color":[32,255,32]}
]
</pre>

#### <img height=16px src=wrench.png> `camera_map`
A JSON object whose attributes name and define the camera(s) provided by the vision recognition service. 
Camera names should be URL friendly. Example:
<pre>
"camera_map":{
  "1":{ ... }
}
</pre>

#### <img height=16px src=wrench.png> _camera_name_
A JSON object that defines a camera and its profiles. Example:
<pre>
"1":{
  "profile_map":{ ... }
}
</pre>

#### <img height=16px src=wrench.png> `profile_map`
A JSON object whose attributes name and define the profile(s) provided by the camera. Example:
<pre>
"profile_map":{
  "gray":{ "cve_names":[ "calc-offset", "locate-part" ] },
  "bgr":{ "cve_names":[ "calc-offset", "locate-part" ] }
}
</pre>

#### <img height=16px src=wrench.png> _profile_name_
A JSON object that defines the profile. Example:
<pre>
"gray":{ "cve_names":[ "calc-offset", "locate-part" ] }
</pre>

#### <img height=16px src=wrench.png> `cve_names`
A JSON array that names the CVEs used in the profile. Example:
<pre>
"cve_names":[ "calc-offset", "locate-part" ] 
</pre>

### See Also
* [[config.json]]
