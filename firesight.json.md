[[Home]] | [[FireREST-CV]]

### CVE Operation
Return/update/delete FireSight JSON specification for vision recognition pipeline that defines a CVE.

* _Example:_ http://firepick:8080/firerest/cv/1/gray/cve/calc-offset/firesight.json

### HTTP GET
* **MIME:** application/json
* **status: 404** Cannot locate CVE or pipeline specification
* **status: 500** Internal application error

### HTTP PUT (if supported)
* **parameter:firesight** FireSight JSON
* **status: 405** Method not supported
* **status: 500** Internal application error

### HTTP DELETE (if supported)
* **status: 404** Cannot locate CVE or pipeline specification
* **status: 405** Method not supported
* **status: 500** Internal application error

### JSON Format
The JSON format for a pipeline is defined on the [FireSight wiki](https://github.com/firepick1/FireSight/wiki).
See individual CVE definitions for restrictions that may apply. 

### See Also
* [[FireREST-CV]]
* [[FireREST-CV-PnP]]

