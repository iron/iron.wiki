## Using [wrk](https://github.com/wg/wrk) HTTP Benchmarking Tool
Assuming you are listening on localhost at port 3000, 
[hello.rs](https://github.com/iron/iron/blob/master/examples/hello.rs) can be benchmarked like following:

(Details of configuration parameters can be found in [wrk README](https://github.com/wg/wrk/blob/master/README))

    $ wrk -t12 -c900 -d10s http://127.0.0.1:3000/

After 10 seconds, results will be presented to standard output

    Running 10s test @ http://127.0.0.1:3000/
      12 threads and 900 connections
      Thread Stats   Avg      Stdev     Max   +/- Stdev
        Latency    53.70ms  103.39ms 387.92ms   85.40%
        Req/Sec     7.98k     9.91k   68.00k    90.06%
      528265 requests in 10.00s, 38.79MB read
      Socket errors: connect 0, read 831, write 0, timeout 615
    Requests/sec:  52828.22
    Transfer/sec:      3.88MB

Now you can bask in the glory of 52K reqs/s