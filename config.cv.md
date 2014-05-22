### _FireREST&trade;/CV_ Computer Vision Configuration
If present, the `config.cv` JSON object indicates that the _FireREST&trade;_ server provides a [FireREST/CV](FireREST CV) camera and computer vision service. The `cv` JSON object has these attributes:

* **cve_map** names and defines [Computer Vision Endpoints](CVE) referenced elsewhere in the configuration object
* **camera_map** names and defines the cameras and vision recognition profiles

##### <img height=16px src=wrench.png> `cve_map`
A JSON object whose attributes name and define the CVEs provided by the vision recognition service. Example:
<pre>
"cve_map": {
  "calc-offset":{ ... },
  "locate-part":{ ... }
  }
}
</pre>

##### <img height=16px src=wrench.png> `cve_map.` _cve_name_ `.firesight`
[FireSight](https://github.com/firepick1/FireSight) pipeline definition. Example:
<pre>
"firesight": [
  {"op":"calcOffset", "name":"model", "minval":0.7, "roi":[350,50,100,100],
    "xtol":32, "ytol":32, "channels":[], "template":"{{saved}}" },
  {"op":"drawRects", "model":"model", "color":[32,255,32]}
]
</pre>

##### <img height=16px src=wrench.png> `camera_map`
A JSON object whose attributes name and define the camera(s) provided by the vision recognition service. Example:
<pre>
"camera_map":{
  "1":{
    "profile_map":{
      "gray":{ "cve_names":[ "calc-offset", "locate-part" ] },
      "bgr":{ "cve_names":[ "calc-offset", "locate-part" ] }
    }
  }
}
</pre>
The camera configuration has the following attributes:

* `profile_map` is a JSON object whose attributes name and define the camera profiles

#### `config.cv.camera_map[` _camera_name_ `].profile_map[` _profile_name_ `].cve_names`
A JSON array of the names of the CVEs used in the camera profile.

