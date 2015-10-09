## Using [wrk](https://github.com/wg/wrk) HTTP Benchmarking Tool
Assuming you are listening on localhost at port 3000, 
[hello.rs](https://github.com/iron/iron/blob/master/examples/hello.rs) can be benchmarked like following:

(Details of configuration parameters can be found in [wrk README](https://github.com/wg/wrk/blob/master/README))

    $ wrk -t12 -c900 -d10s http://127.0.0.1:3000/

After 10 seconds, results will be presented to standard output

```
wrk -t12 -c900 -d10s http://localhost:3000
Running 10s test @ http://localhost:3000
  12 threads and 900 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    51.88ms   58.45ms 150.84ms   74.89%
    Req/Sec     3.38k     2.82k   19.78k    81.47%
  286421 requests in 10.02s, 31.14MB read
  Socket errors: connect 661, read 187, write 0, timeout 3541
Requests/sec:  28593.69
Transfer/sec:      3.11MB
```

Now you can bask in the glory of 28.5K reqs/s

## Benchmark setup

Above benchmark was performed on the following:

#### Client Hardware

      Model Name: MacBook Pro
      Model Identifier: MacBookPro11,3
      Processor Name: Intel Core i7
      Processor Speed: 2.8 GHz
      Number of Processors: 1
      Total Number of Cores: 4
      L2 Cache (per Core): 256 KB
      L3 Cache: 6 MB
      Memory: 16 GB


#### Server Hardware

      Model Name: MacBook Pro
      Model Identifier: MacBookPro11,3
      Processor Name: Intel Core i7
      Processor Speed: 2.8 GHz
      Number of Processors: 1
      Total Number of Cores: 4
      L2 Cache (per Core): 256 KB
      L3 Cache: 6 MB
      Memory: 16 GB


#### Network Information

Client and server were connected as follows:

???