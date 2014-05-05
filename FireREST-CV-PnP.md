### [FireREST](Home) Pick and Place Computer Vision Endpoints
Each [[CVE]] used for pick-and-place operations is defined here.
Given paths assume a path prefix that specifies a camera (e.g., `http://scn411/firerest/cv/1/`)

### Calculate image offset
The **calc-offset** CVE calculates the offset between the current camera image and a saved image. 
The processed computer vision data model is defined by 
[calcOffset](https://github.com/firepick1/FireSight/wiki/op-calcOffset):

* _Example:_ http://scn411/firerest/cv/1/calc-offset/[[process.json]]

### Locate part by comparing current camera image with saved background
The **locate-part** CVE calculates the RotatedRect for the minimum area rectangle of the part shown in the current camera image.
The part is detected by subtracting a previously saved background image.
Return JSON model containing [minAreaRect stage model](https://github.com/firepick1/FireSight/wiki/op-minAreaRect).

* _Example:_ http://scn411/firerest/cv/1/locate-part/[[process.json]]

