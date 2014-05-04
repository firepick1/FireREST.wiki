[Overview](FireREST-CV)

#### Pick and Place Computer Vision Endpoints
Each [[CVE]] used for pick-and-place operations is defined here.
Given paths assume a path prefix that specifies a camera (e.g., `http://scn411/firerest/cv/1/`)

#### Calculate image offset
The **calc-offset** CVE calculates the offset between the current camera image and a saved image. 

_Example:_ http://scn411/firerest/cv/1/calc-offset/model.json

<table>
<tr> <th>File</th><th>HTTP</th><th>Function</th> </tr>
<tr>
<td>model.json</td><td>GET</td>
<td>Return JSON model containing <a href="https://github.com/firepick1/FireSight/wiki/op-calcOffset">calcOffset stage model</a>. </td>
</tr>
<tr>
<td>save.json</td><td>GET</td>
<td>Save camera image for later comparison</td>
</tr>
<tr>
<td>pipeline.json</td><td>GET</td>
<td>Return FireSight JSON pipeline specification</td>
</tr>
</table>

#### Locate part by comparing current camera image with saved background
The **locate-part** CVE calculates the RotatedRect for the minimum area rectangle of the part shown in the current camera image.
The part is detected by subtracting a previously saved background image.

_Example:_ http://scn411/firerest/cv/1/locate-part/model.json

<table>
<tr> <th>File</th><th>HTTP</th><th>Function</th> </tr>
<tr>
<td>model.json</td><td>GET</td>
<td>Return JSON model containing <a href="https://github.com/firepick1/FireSight/wiki/op-minAreaRect">minAreaRect stage model</a>. </td>
</tr>
<tr>
<td>save.json</td><td>GET</td>
<td>Save camera image as a background for later comparison</td>
</tr>
<tr>
<td>pipeline.json</td><td>GET</td>
<td>Return FireSight JSON pipeline specification</td>
</tr>
</table>
