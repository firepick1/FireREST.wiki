### [FireREST](Home) Pick and Place Computer Vision Endpoints
Each [[CVE]] used for pick-and-place operations is defined here.
Given paths assume a path prefix that specifies a camera (e.g., `http://scn411/firerest/cv/1/`)

### Calculate image offset (cve/calc-offset)
The **calc-offset** CVE is useful for calibration and positioning.
The CVE calculates the offset between the current camera image and a saved image. 
The processed computer vision data model is defined by 
[calcOffset](https://github.com/firepick1/FireSight/wiki/op-calcOffset):

* _Example:_ http://scn411/firerest/cv/1/cve/calc-offset/[[process.json]]

### Locate part (cve/locate-part)
THe **locate-part** CVE is used to determine part location to determine X, Y, and A error offsets from a known 
pickup tip image position.
The CVE calculates the RotatedRect for the minimum area rectangle of the part shown in the current camera image.
The part is detected by subtracting a previously saved background image.
Return JSON model containing [minAreaRect stage model](https://github.com/firepick1/FireSight/wiki/op-minAreaRect).

* _Example:_ http://scn411/firerest/cv/1/cve/locate-part/[[process.json]]

### See Also
* [[FireREST-CV]]
