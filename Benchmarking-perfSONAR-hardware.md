This page list a few ways one can benchmark perfSONAR hardware to see how they perform under different testing load: high throughput, high packet rate and possibly others.  While we don't want to list specific hardware recommendations, we provide here some commands that one can run to see how good specific hardware is behaving with regards to some specific tests. And then discuss what conclusions we can draw from numbers.

In time, we might provide scripts to automate this benchmarking process.

## Testing conditions
The best is to have 2 perfSONAR devices connected back to back, so to take any network element out of the equation.  Unless stated otherwise, the perfSONAR stack is the default one and the [kernel tuning parameters](https://docs.perfsonar.net/manage_tuning.html) are the one provided by the `perfsonar-toolkit-sysctl` package.

## Packet rate
To test if the hardware can generate high packet rate, latency tests with high frequency is a useful benchmark (the `-i` parameter is giving the interval between packets, in seconds).  pScheduler is using `owping` to perform those tests.

### Commands examples

```
pscheduler task latency -p 1008 -i 0.00001 -c 100000
pscheduler task latency -p 1008 -i 0.00001 -c 300000
pscheduler task latency -p 1008 -i 0.00001 -c 600000
```

Verify the number of packets actually sent and the number of packets lost.

- If the number of packets sent is smaller than the requested count (`-c`) the hardware is probably limited by a CPU bottleneck.
- If there are packets lost (and the network/cable is good) it is probably a receiving NIC bottleneck.

## Throughput
To test for CPU bound throughput with high-speed network cards (100 Gbps at the moment), a iperf3 run is usually all that it takes.

To test for NIC/network bound throughput with high-speed network cards, one should run a multi-threaded iperf2 or an ethr test.
