[[Home]] > [[FireREST-CNC]]

### Computer Numerical Control (CNC) REST API
_FireREST CNC_ is a 
[REST](http://en.wikipedia.org/wiki/Representational_state_transfer) 
API for Computer Numerical Control (CNC) device controllers and simulators.

### Device Control Endpoint (DCE)
A FireREST server can support
multiple, named Device Control Endpoints (DCE). Each DCE is a nexus for
locally coordinated action and is typically associated with a single
motion controller. For example, a dual-gantry XYZ machine 
might work best with two 3-axis DCEs, or it could have a single 6-axis DCE.
Here is a sample _FireREST CNC_ url that refers to a DCE named, "tinyg".

* _Example:_ http://firepick:8080/firerest/cnc/tinyg/gcode.fire

### DCE REST Resources
Each DCE can support one or more REST resources:
<table> <tr><th>Resource</th><th>DCE Operation</th></tr>
<tr><th>[[gcode.fire]]</th> <td>Execute given [GCODE](http://en.wikipedia.org/wiki/G-code) command</td></tr>
<tr><th>[[properties.json]]</th> <td>Read/write configurable parameters (if supported)</td></tr>
</table>

### See Also
* [[FireREST-CV]]
