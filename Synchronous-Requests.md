[[Home]] | [[FireREST-CV]]

### Cached Requests
FireREST is designed to respond quickly to client requests without blocking.
Work is performed in a background thread and the results are made available on subsequent requests.
This _cached_ mode of operation is most efficient for continuous monitoring.

<pre>
http://firepick:8080/firerest/cv/1/gray/cve/calc-offset/process.fire
</pre>

### Synchronous, Blocking Requests
FireREST also provides _synchronous blocking requests_. Blocking requests 
guarantee that the request will use the most current information. However,
blocking requests should be used sparingly and never for monitoring.
To specify a blocking request, simply add `/sync` to the request URL as shown below:

<pre>
http://firepick:8080/firerest/sync/cv/1/gray/cve/calc-offset/process.fire
</pre>

