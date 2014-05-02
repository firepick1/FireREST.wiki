Originally designed for pick-and-place use cases,
_FireREST CV_ is a computer vision (CV) [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) 
service used in networked manufacturing.
_FireREST CV_ integrates _smart camera nodes (SCN)_ into a factory network. Each smart camera node is
a _single board computer (SBC)_ with one or more dedicated cameras. 
A smart camera node handles multiple computer vision use cases (e.g., "recognize part", "calculate image offset"). 
Each use case is implemented as a _computer vision endpoint (CVE)_ 
having REST commands for that use case.

<img src="FireREST-CV.jpg">

### REST Camera Selection and Operations
Although most SBC's will have one camera, some SBC's such as Raspberry Pi Compute Module support two cameras.
The first segment of a _FireREST-CV_ URL specifies a camera by its index. In most cases, the camera index will be `1`: 
>http://scn411/firerest/cv/1/...

The raw image output of the selected camera is available as JPG for efficient bandwidth usage:
>http://scn411/firerest/cv/1/image.jpg
<table>
<tr><th>HTTP</th><th>MIME</th><th>Camera Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;image/jpeg</td>
<td>Return raw camera image as lossy but highly compressed JPEG image</td>
</tr>
</table>

The raw image output of the selected camera is also available as PNG, which is lossless:
>http://scn411/firerest/cv/1/image.png
<table>
<tr><th>HTTP</th><th>MIME</th><th>Camera Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;image/png</td>
<td>Return raw camera image as lossless PNG image</td>
</tr>
</table>

### REST CVE Selection and Configuration
Each computer vision endpoint:

1. is defined by a [FireSight](https://github.com/firepick1/FireSight/wiki) JSON vision recognition pipeline
1. has access to the current image of its camera 
1. can store the current image of its camera for later comparison
 
The keyword `cve`, followed by the CVE name (e.g., _cveabc_), specifies a CVE:
>http://scn411/firerest/cv/1/cve/cveabc/...

Following the CVE name is the path segment that specifies the CVE operation. In particular, the
FireSight pipeline definition of the CVE is accessed using:
>http://scn411/firerest/cv/1/cve/cveabc/firesight.json
<table>
<tr><th>HTTP</th><th>MIME</th><th>CVE Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;application/json (UTF-8)</td>
<td>Return the JSON definition of the named FireSight pipeline (or HTTP 404)</td>
</tr>
<tr>
<td>POST</td>
<td>application/json (UTF-8)&rarr;n/a</td>
<td>Define a new CVE or update an existing CVE with the provided FireSight pipeline (or HTTP 404, 405)</td>
</tr>
<tr>
<td>DELETE</td>
<td>&rarr;n/a</td>
<td>Delete CVE (or HTTP 404, 405)</td>
</tr>
</table>

### REST CVE Vision Recognition
The latest CVE pipeline image output is cached for operator monitoring.
>http://scn411/firerest/cv/1/cve/pipeline.jpg
<table>
<tr><th>HTTP</th><th>MIME</th><th>CVE Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;image/jpeg</td>
<td>Latest pipeline image output from any CVE on the smart camera node (or HTTP 500)</td>
</tr>
</table>

The current image output of a CVE's FireSight vision recognition pipeline is available as JPG for efficient bandwidth usage:
>http://scn411/firerest/cv/1/cve/cveabc/pipeline.jpg
<table>
<tr><th>HTTP</th><th>MIME</th><th>CVE Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;image/jpeg</td>
<td>Process current camera image and return FireSight pipeline output as lossy but highly compressed JPEG image (or HTTP 404, 500)</td>
</tr>
</table>

The current image output of a CVE's FireSight vision recognition pipeline is also available as PNG, which is lossless:
>http://scn411/firerest/cv/1/cve/cveabc/pipeline.png
<table>
<tr><th>HTTP</th><th>MIME</th><th>CVE Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;image/png</td>
<td>Process current camera image and return FireSight pipeline output as lossless PNG image (or HTTP 404, 500)</td>
</tr>
</table>

The model output of a CVE's FireSight vision recognition pipeline is provided as JSON:
>http://scn411/firerest/cv/1/cve/cveabc/model.json
<table>
<tr><th>HTTP</th><th>MIME</th><th>CVE Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;application/json (UTF-8)</td>
<td>Process the current camera image and return FireSight pipeline JSON model output (or HTTP 404, 500)</td>
</tr>
</table>

Save current camera image for later use only by the given CVE. 
CVE's have individual image storage, which is useful for FireSight pipelines that
compare current and prior camera images. 
>http://scn411/firerest/cv/1/cve/cveabc/save
<table>
<tr><th>HTTP</th><th>MIME</th><th>Camera Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;applicaiton/json</td>
<td>Save current camera image as `saved.png`. (or HTTP 404, 405, 500)</td>
</tr>
</table>

Return saved camera image:
>http://scn411/firerest/cv/1/cve/cveabc/saved.png
<table>
<tr><th>HTTP</th><th>MIME</th><th>Camera Operation</th></tr>
<tr>
<td>GET</td>
<td>&rarr;image/png</td>
<td>Return saved image (or HTTP 404 Not Found)</td>
</tr>
</table>

### Implementation Strategy
The FireREST-CV REST protocol can be implemented in stages. The first provides basic functionality. The rest 
can be implemented later as needed:

1. FireREST-CV Core: HTTP GET support without video. Secure and easy to implement.
1. FireREST-CV CVE Update: Dynamic reconfiguration of existing CVEs (e.g., POST). Security considerations apply.
1. FireREST-CV CVE Create: Dynamic management of CVE collections (e.g., DELETE). Security considerations apply.
1. Streaming video: Streaming video loads the smart camera node as well as the network. As SBC's become more powerful, this will be less of a concern.

Server implementations can use standard CGI to invoke the FireSight 
executable. This will be quick to implement but will generally not be as performant as an implementation
which can keep software modules and data in memory. 

