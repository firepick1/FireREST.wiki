[[Home]] > [[FireREST-CNC]]

### Computer Numerical Control (CNC) REST API
_FireREST CNC_ is a 
[REST](http://en.wikipedia.org/wiki/Representational_state_transfer) 
API for Computer Numerical Control (CNC) device controllers and simulators.

### Device Control Endpoint (DCE)
A FireREST server can support
multiple, named Device Control Endpoints (DCE). The following example
shows a DCE named, "tinyg".

* _Example:_ http://firepick:8080/firerest/cnc/tinyg/gcode.fire

### DCE REST Resources
The REST resources provided by each DEC are listed in the following table:
<table> <tr><th>Resource</th><th>Camera Operation</th></tr>
<tr><th>[[gcode.fire]]</th> <td>Execute given [GCODE](http://en.wikipedia.org/wiki/G-code) command</td></tr>
<tr><th>[[properties.json]]</th> <td>Read/write configurable parameters (if supported)</td></tr>
</table>

### See Also
* [[FireREST-CV]]
