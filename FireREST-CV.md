#### Overview
Originally designed for pick-and-place use cases,
_FireREST CV_ is a computer vision (CV) [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) 
service used in networked manufacturing.
_FireREST CV_ integrates _smart camera nodes (SCN)_ into a factory network. Each smart camera node is
a _single board computer (SBC)_ with one or more dedicated cameras. 
A smart camera node handles multiple computer vision use cases (e.g., "recognize part", "calculate image offset"). 
Each use case is implemented as a _computer vision endpoint (CVE)_ 
having REST commands for that use case.

<img src="FireREST-CV.jpg">

#### REST Camera Selection and Operations
Although most SBC's will have one camera, some SBC's such as Raspberry Pi Compute Module support two cameras.
The first segment of a _FireREST-CV_ URL specifies a camera by its index. In most cases, the camera index will be `1`: 

* _Example:_ http://scn411/firerest/cv/1/...

Each camera has individual resources:
<table> <tr><th>Resource</th><th>Camera Operation</th></tr>
<tr><th>[[camera.jpg]]</th> <td>Return current camera image.</td></tr>
</table>

Although not required, cameras will normally have one or more computer vision endpoints (CVEs).

#### REST Camera Computer Vision Endpoints
Each computer vision endpoint (CVE) is designed a particular use case. The CVE:

1. is defined by a [FireSight](https://github.com/firepick1/FireSight/wiki) JSON vision recognition pipeline
1. has access to the current image of its camera 
1. can store the current image of its camera for later comparison
 
The CVE name (e.g., _calc-offset_) follows the `cve` keyword in the REST path directly after the camera specification:

* _Example:_ http://scn411/firerest/cv/1/cve/calc-offset/...

The CVE resource follows the CVE name:

* _Example:_ http://scn411/firerest/cv/1/cve/calc-offset/firesight.json

#### REST CVE Resources
Each CVE provides the following vision recognition resources:
<table> <tr><th>Resource</th><th>CVE Operation</th></tr>
<tr><th>[[process.json]]</th> <td>Process the current camera image and return the resulting JSON data model.</td></tr>
<tr><th>[[firesight.json]]</th> <td>Return/update FireSight JSON pipeline that implements a vision recognition use case.</td></tr>
<tr><th>[[save.json]]</th> 
  <td>Save current camera image for later use only by the given CVE.  
  CVE's have individual image storage, which is useful for 
  FireSight pipelines that compare current and prior camera images.</td></tr>
<tr><th>[[saved.png]]</th> <td> Return saved camera image.</td></tr>
<tr><th>[[output.jpg]]</th> <td> Return pipeline image from last pipeline invocationg triggered by [[save.json]].</td></tr>
</table>

#### Implementation Strategy
The FireREST-CV REST protocol can be implemented in stages. The first provides basic functionality. The rest 
can be implemented later as needed:

1. FireREST-CV Core: HTTP GET support without video. Secure and easy to implement.
1. FireREST-CV CVE Update: Dynamic reconfiguration of existing CVEs (e.g., POST). Security considerations apply.
1. FireREST-CV CVE Create: Dynamic management of CVE collections (e.g., DELETE). Security considerations apply.
1. Streaming video: Streaming video loads the smart camera node as well as the network. As SBC's become more powerful, this will be less of a concern.

Server implementations can use standard CGI to invoke the FireSight 
executable. This will be quick to implement but will generally not be as performant as an implementation
which can keep software modules and data in memory. 

#### See Also
* [[FireREST-CV-PnP]] Pick-and-place CVEs
