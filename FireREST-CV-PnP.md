#### Pick and Place Computer Vision Endpoints
The CVEs used for pick-and-place operations are defined here.
Given paths assume a path prefix that specifies a camera (e.g., `http://scn411/firerest/cv/1/`)


#### cve/calc-offset/_file_
Calculate the offset between the current camera image and a saved image.
<table>
<tr> <th>File</th><th>HTTP</th><th>Function</th> </tr>
<tr>
<th>model.json</th><th>GET</th>
<td>Return JSON model containing <a href="https://github.com/firepick1/FireSight/wiki/op-calcOffset">calcOffset stage model</a>. </td>
</tr>
<tr>
<th>pipeline.json</th><th>GET</th>
<th>cve/calc-offset/pipeline.json(GET)</th>
<td>Return FireSight JSON pipeline specification</td>
</tr>
<tr>
<th>save.json</th><th>GET</th>
<td>Save camera image for later comparison</td>
</tr>
</table>

#### cve/locate-part
