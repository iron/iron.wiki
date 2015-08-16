## Using [wrk](https://github.com/wg/wrk) HTTP Benchmarking Tool
Assuming you are listening on localhost at port 3000, 
[hello.rs](https://github.com/iron/iron/blob/master/examples/hello.rs) can be benchmarked like following:

(Details of configuration parameters can be found in [wrk README](https://github.com/wg/wrk/blob/master/README))

    $ wrk -t12 -c900 -d10s http://127.0.0.1:3000/

After 10 seconds, results will be presented to standard output

```
Running 10s test @ http://127.0.0.1:3000/
  12 threads and 900 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.49ms    2.51ms   7.66ms   78.51%
    Req/Sec     7.42k     4.22k   18.78k    60.69%
  843121 requests in 10.00s, 61.91MB read
  Socket errors: connect 0, read 885, write 0, timeout 1973
Requests/sec:  84312.70
Transfer/sec:      6.19MB
```

Now you can bask in the glory of 84K reqs/s

## Benchmark setup

Above benchmark was performed on the following:

#### Client Hardware

* Number of client machines: ???
* OS: ???
* CPU: ???
* Network Interface Controller: ???

#### Server Hardware

* OS: ???
* CPU: ???
* Network Interface Controller: ???

#### Network Information

Client and server were connected as follows:

???