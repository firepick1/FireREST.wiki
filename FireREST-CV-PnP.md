#### Pick and Place Computer Vision Endpoints
The CVEs used for pick-and-place operations are defined here.
Given paths assume a path prefix that specifies a camera (e.g., `http://scn411/firerest/cv/1/`)


#### Calculate image offset
The **calc-offset** CVE calculates the offset between the current camera image and a saved image.
<table>
<tr> <th>cve/calc-offset/</th><th>HTTP</th><th>Function</th> </tr>
<tr>
<th>model.json</th><td>GET</td>
<td>Return JSON model containing <a href="https://github.com/firepick1/FireSight/wiki/op-calcOffset">calcOffset stage model</a>. </td>
</tr>
<tr>
<th>pipeline.json</th><td>GET</td>
<td>Return FireSight JSON pipeline specification</td>
</tr>
<tr>
<th>save.json</th><td>GET</td>
<td>Save camera image for later comparison</td>
</tr>
</table>

#### cve/locate-part
