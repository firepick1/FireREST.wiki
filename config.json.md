### FireREST Configuration
This document is the reference document for _FireREST&trade;_ configuration,
which is specified by _config.json_. The _config.json_ document enumerates and defines supported _FireREST&trade;_ services and protocols for client as well as server discovery. 

### Example
Here is an example of _config.json_:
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

#### `config` Root Object
The _config.json_ document is a JSON object with the following attributes:

* **FireREST** FireREST global configuration (see below)
* **cv** if present, this attribute declares the [FireREST/CV computer vision configuration](config.cv)

#### `config.FireREST` General Configuration
The **FireREST** attribute of the _config.json_ object defines _FireREST&trade; metadata.
<pre>"FireREST":{"title":"Raspberry Pi FireFUSE","provider":"FireFUSE"}</pre>

* **title** descriptive text for humans
* **provider** specifies the service provider implementation. This can be: 
`Demo` for static content,
`FireFUSE` for FireFUSE implementations (e.g., Raspberry Pi)

