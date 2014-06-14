### Computer Vision REST API
Originally designed for pick-and-place use cases,
_FireREST CV_ is a computer vision (CV) [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) 
service used in networked manufacturing.
_FireREST CV_ integrates _smart camera nodes (SCN)_ into a factory network. Each smart camera node is
a _single board computer (SBC)_ with one or more dedicated cameras. 
A smart camera node handles multiple computer vision use cases (e.g., "recognize part", "calculate image offset"). 
Each use case is implemented as a _computer vision endpoint (CVE)_ 
having REST commands for that use case.

<img src="FireREST-CV.jpg">

### REST Camera Resources
Although most SBC's will have one camera, some SBC's such as Raspberry Pi Compute Module support two cameras.
The first segment of a _FireREST-CV_ URL specifies a camera by its index. In most cases, the camera index will be `1`: 

* _Example:_ http://firepick:8080/firerest/cv/1/...

Following the camera index is the name of the camera profile. The _gray_ profile is standard. The _bgr_ profile 
(i.e., Blue/Green/Red) is available for color cameras. Other profiles may be added in the future. 

* _Example:_ http://firepick:8080/firerest/cv/1/gray/...

Following the camera profile is the name of a camera resource.

* _Example:_ http://firepick:8080/firerest/cv/1/gray/camera.jpg

<table> <tr><th>Resource</th><th>Camera Operation</th></tr>
<tr><th>[[camera.jpg]]</th> <td>Return current camera image.</td></tr>
<tr><th>[[monitor.jpg]]</th> <td>Return monitoring image for operator.</td></tr>
<tr><th>[[output.jpg]]</th> <td> Return pipeline image from last pipeline invocationg triggered by [[save.fire]].</td></tr>
<tr><th>[[cve]]</th> <td>computer vision endpoints.</td></tr>
</table>

Although not required, cameras will normally have one or more computer vision endpoints.

### REST Computer Vision Endpoints
Each [[CVE]] handles a single use case. 
For example, to locate a part in the camera's field of view, we might use the following CVE resource:

* _Example:_ http://firepick:8080/firerest/cv/1/gray/cve/locate-part/process.fire

The returned JSON object gives us the part's location and orientation:
<pre>
{
  ...
  "part":{
    "rects":[
      {
        "x":62.514705657958984,
        "y":127.30883026123047,
        "width":43.560646057128906,
        "height":27.268278121948242,
        "angle":-59.036239624023438
      }
    ],
    "points":796
  },
  ...
}
</pre>

### REST CVE Resources
Each CVE provides one or more of the resources. 
Resource availability depends on CVE design and implementation.
<table> <tr><th>Resource</th><th>CVE Operation</th></tr>
<tr><th>[[process.fire]]</th> <td>Process the current camera image and return the resulting JSON data model. (Required)</td></tr>
<tr><th>[[save.fire]]</th> 
  <td>Save current camera image for later use only by the given CVE.  
  CVE's have individual image storage, which is useful for 
  FireSight pipelines that compare current and prior camera images. (Required for some CVEs)</td></tr>
<tr><th>[[firesight.json]]</th> <td>Return/update FireSight JSON pipeline that implements a vision recognition use case. (If supported)</td></tr>
<tr><th>[[properties.json]]</th> <td>Return/update JSON CVE properties for FireSight pipeline. (If supported)</td></tr>
<tr><th>[[saved.png]]</th> <td> Return saved camera image. (If supported)</td></tr>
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

### See Also
* [[FireREST-CV-PnP]] Pick-and-place CVEs
