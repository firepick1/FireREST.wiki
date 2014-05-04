#### CVE Operation
Saves current camera image as [[saved.png]] for later use by the CVE.
Returns JSON model with information about the saved image.

_Example:_ http://svn411/firerest/cv/1/cve/calc-offset/save.json

#### HTTP 
* **method:** GET
* **input:** n/a
* **output:** application/json
* **parameters:** n/a
* **status: 404" Unknown CVE
* **status: 500" Internal application error

#### JSON Output
The returned JSON provides information about the saved camera image:
<pre>{"camera":{"time":"5607.8"}}</pre>

* **time** timestamp provided for relative timing with resolution in seconds.


