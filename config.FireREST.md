### FireREST Configuration
This document is the reference document for _FireREST&trade;_ configuration,
which is specified by _config.json_. The _config.json_ document enumerates and defines supported _FireREST&trade;_ services and protocols for client as well as server discovery. 

### Example
Here is an example of _config.json_:
<pre>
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

#### <img height=16px src=wrench.png> `FireREST`
Maps to general servvice configuration.
Example: <pre>{ "FireREST":{"title":"Raspberry Pi FireFUSE","provider":"FireFUSE"}</pre>

#### <img height=16px src=wrench.png> `title`
Maps to JSON string with a descriptive title for the _FireREST&trade;_ service.
Example: <pre>"title":"Raspberry Pi FireFUSE"</pre>

#### <img height=16px src=wrench.png> `provider`
Maps to JSON string that determines the content source for the service:

* `Demo` static demonstration content
* `FireFUSE` live camera content provided by FireFUSE.

Example: <pre>"title":"Raspberry Pi FireFUSE"</pre>

