[[Home]] | [[FireREST-CV]]

### CVE Operation
Saves current camera image as [[saved.png]] for later use by the CVE.
Returns JSON model with information about the saved image.

* _Example:_ http://firepick:8080/firerest/cv/1/gray/cve/calc-offset/save.fire

### HTTP GET
* **output:** application/json
* **status 404** Unknown CVE
* **status 500** Internal application error

### JSON Output
The returned JSON provides information about the saved camera image:
<pre>{"camera":{"time":"5607.8"}}</pre>

* **time** timestamp provided for relative timing with resolution in seconds.

### See Also
* [[FireREST-CV]]
* [[FireREST-CV-PnP]]

