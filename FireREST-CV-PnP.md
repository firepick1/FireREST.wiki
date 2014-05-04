#### Pick and Place Computer Vision Endpoints
The CVEs used for pick-and-place operations are defined here.
Given paths assume a path prefix that specifies a camera (e.g., `http://scn411/firerest/cv/1/`)


#### cve/calc-offset
Calculate the offset between the current camera image and a saved image.
<table>
<tr>
<th>cve/calc-offset/model.json (GET)</th>
<td>JSON model containing <a href="https://github.com/firepick1/FireSight/wiki/op-calcOffset">calcOffset stage model</a>. </td>
</tr>
<tr>
<th>cve/calc-offset/pipeline.json(GET)</th>
<td>FireSight JSON pipeline specification</td>
</tr>
<tr>
<th>cve/calc-offset/save.json(GET)</th>
<td>save camera image for later comparison</td>
</tr>
</table>

#### cve/locate-part
