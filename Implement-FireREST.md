[[Home]] | [[FireREST-CV]]

### Implementation Strategy
The easiest way to implement a smart camera node that supports FireREST is to use Linux.
Linux is available on most embedded systems. 
FireREST requires the compute power of a [Raspberry Pi](REF Raspberry Pi) or better.
Arduino's won't be able to handle the vision recognition.

On Linux systems, [FUSE](http://fuse.sourceforge.net/) is a great way to implement FireREST. 
With FUSE, you can implement a virtual file system with the FireREST resource hierarchy.
Then use NodeJS to implement the FireREST protocol by mapping URLs to FUSE file paths.
As a side benefit, the FUSE file system can be used directly by local applications 
to access FireREST functions.

### Staged Implementation
Implement the FireREST-CV REST protocol in stages according to need:

1. FireREST-CV Core: HTTP GET support without video. Secure and easy to implement. This is sufficient for most people.
1. FireREST-CV CVE Update: Dynamic reconfiguration of existing CVEs (e.g., POST). Security considerations apply.
1. FireREST-CV CVE Create: Dynamic management of CVE collections (e.g., DELETE). Security considerations apply.
1. Streaming video: Streaming video loads the smart camera node as well as the network. As SBC's become more powerful, this will be less of a concern.

Server implementations can use standard CGI to invoke the FireSight 
executable. This will be quick to implement but will generally not be as performant as an implementation
which can keep software modules and data in memory. 

### See Also
* [[FireREST-CV-PnP]] Pick-and-place CVEs
