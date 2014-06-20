[[Home]] | [[FireREST-CV]]

There are many things you can do to improve/degrade the performance of a FireREST&trade; network.

### Load Tests
FireREST provides a [load test for benchmarking](https://github.com/firepick1/FireREST/blob/master/test/load).
Load test output is written to `target/load.log`.
Compare your `target/load.log` with other logs in the _test_ folder.
* [Raspberry Pi: High overclock, 30MB/s SD heavily used, wired network](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-wired.log)
* [Raspberry Pi: High overclock, 30MB/s SD heavily used, but re-imaged, wired network](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-dd-wired.log)
* [Raspberry Pi: High overclock, 30MB/s SD heavily used, wi-fi network](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-edimax.log).

### Use Wired Networks
Although we commonly focus on _bandwidth_ as a measure of network speed, a more important
consideration for manufacturing is _response latency_. FireREST&trade; requests fall into two groups:

1. **Readily available large data chunks** such as JPG images.
1. **Small data chunks with processing delays** such as JSON responses from FireSight pipelines

Network protocols are designed to work quickly with responsive nodes. The corollary is that
slow nodes will exhibit latency. For example, a Raspberry Pi on a 
[wired network](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-wired.log) will typically 
respond to a [[process.fire]] request about 1.5 times faster than on a 
[wi-fi network](https://github.com/firepick1/FireREST/blob/master/test/sd30MB-edimax.log).

### Use Fast and Fresh SD Cards
Single board computers often use SD cards for data storage.
Use high-quality SD cards with data transfer speeds of 30MB/s or higher.
Additionally, SD cards slow down (as much as 4x slower) after repeated writes.
Replace or reformat SD cards after prolonged use. [GParted](http://gparted.org/) or other similar
software will freshen up your SD card by minimizing the SD card partition. Expand the partition
after minimizing and you'll get your speed boost.

Transfer speeds do make some difference. Benchmarks suggest as much as 1.2x speed boost can be
had with a card that's twice as fast. However, it may not be worth the cost:

* [SD card 45MB/s](https://github.com/firepick1/FireREST/blob/master/test/sd45MB-wired.log) 
* [SD card 80MB/s](https://github.com/firepick1/FireREST/blob/master/test/sd80MB-wired.log)

### Use Grayscale
Color is prettier, but if you can use grayscale, your FireREST/CV CVEs will only have to deal with 1/3 the information
and will run faster. For example, CVE _locate-part_ will typically run about 1.6x faster in the _gray_ profile instead
of the _bgr_ profile.

### See Also
* [[Raspberry-Pi-Benchmarks]]

