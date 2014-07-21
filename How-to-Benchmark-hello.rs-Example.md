## Using [wrk](https://github.com/wg/wrk) HTTP Benchmarking Tool
Assuming you are listening on localhost at port 3000, 
[hello.rs](https://github.com/iron/iron/blob/master/examples/hello.rs) can be benchmarked like following:

(Details of configuration parameters can be found in [wrk README](https://github.com/wg/wrk/blob/master/README))

    $ wrk -t12 -c900 -d10s http://127.0.0.1:3000/

After 10 seconds, results will be presented to standard output

    Running 10s test @ http://127.0.0.1:3000/
      12 threads and 900 connections
      Thread Stats   Avg      Stdev     Max   +/- Stdev
        Latency    42.09ms   25.01ms 634.55ms   98.53%
        Req/Sec     1.59k   568.67     2.04k    82.83%
      177802 requests in 9.99s, 11.91MB read
      Socket errors: connect 0, read 0, write 0, timeout 533
    Requests/sec:  17793.60
    Transfer/sec:      1.19MB

Now you can bask in the glory of 17K reqs/s