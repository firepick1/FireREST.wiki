There are many things you can do to improve/degrade the performance of a FireREST network.

### Wi-Fi is slow
Although we commonly focus on _bandwidth_ as a measure of network speed, a more important
consideration is _response latency_. FireREST requests fall into two groups:

1. **Readily available large data chunks** such as JPG images.
1. **small data chunks with processing delays** such as JSON responses from FireSight pipelines

Network protocols are designed to work quickly with responsive nodes. The corollary is that
slow nodes will exhibit latency. For example, a Raspberry Pi on a 
[wired network](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-wired.log) will typically 
respond to a [[process.json]] request about 1.7 times faster than on a 
[wi-fi network](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-edimax.log).


