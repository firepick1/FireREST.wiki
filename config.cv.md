### _FireREST&trade;/CV_ Computer Vision Configuration
If present, the `config.cv` JSON object indicates that the _FireREST&trade;_ server provides a [FireREST/CV](FireREST CV) camera and computer vision service. The `cv` JSON object has these attributes:

* **cve_map** names and defines [Computer Vision Endpoints](CVE) referenced elsewhere in the configuration object
* **camera_map** names and defines the cameras and vision recognition profiles

### `config.cv.cve_map`
A JSON object whose attributes name and define the CVEs provided by the vision recognition service. Example:
<pre>
"calc-offset":{
  "firesight": [
    {"op":"calcOffset", "name":"model", "minval":0.7, "roi":[350,50,100,100],
      "xtol":32, "ytol":32, "channels":[], "template":"{{saved}}" },
    {"op":"drawRects", "model":"model", "color":[32,255,32]}
  ]
}
</pre>

### `config.cv.camera_map`

