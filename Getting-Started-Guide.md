Since XMap is fully compatible with ZMap, thanks to the [ZMap's Getting Started Guide](https://github.com/zmap/zmap/wiki/Getting-Started-Guide), you already have a reference for quickly getting started with XMap. However, XMap is reimplemented and improved thoroughly from ZMap, and its usage differs from ZMap in some aspects. Next, we will focus on **IPv6** and provide you with a new guide.

## Installation
XMap is available through many common package managers, or you can compile from source. Full instructions are available [here](https://github.com/idealeer/xmap/blob/master/INSTALL.md). To check that you've installed everything correctly, run with `xmap --version`. We recommend using version 2.0.2 currently.

## ⚠️ Warning on Scanning Rate

By default, XMap will scan as fast as your network card allows. Since XMap directly composes Ethernet frames, it doesn't have any concept of congestion control (as you'd get by default with TCP).
This has two potential pitfalls:

* _Target Network DoS:_ If you scan a small subnet (e.g., a single organization) at a very high rate, you can easily accidentally DOS the destination network. We recommend *not* running scans at 1Gbps or faster unless you're scanning the full Internet. You'll have more success running at a rate closer under 10Mbps if you're scanning a single network. 

* _Source Network overload:_ Regardless of how many hosts you are scanning, you also risk the possibility of overloading your _source_ network (i.e., the network you're using to scan the Internet). Many pieces of network equipment that advertise only _throughput_ numbers (e.g., 1Gbps) cannot handle that full speed using minimum sized packets (since this requires handling the theoretical maximum packet per second rate of the equipment.) 

To reduce the impact on destination networks, XMap scans in-scope IP addresses in a random order. This means the load in a given time period placed on a target subnet depends both on XMap's rate of scanning and the size of the target range.

⚠️**Note:** We equip XMap with address random generation and exclusion. The key module is the **address generation module**, providing an all address space random permutation. Unlike ZMap, which can only permute the rear segment of the 32-bit IPv4 address, XMap could **permute all the address space with any length and at any position**, such as the space between the 20th and 25th bit of `2001:db8::/20-25` and `192.168.0.0/20-25`. We leverage GMP to implement the address generation module.Nonetheless, GMP just provides a big integer library, and all the related data structures and functions should be **rewritten**, including the tree structure to present addresses, the blocklist structure to ignore addresses, the cyclic module to form a succeeding address, and the expression structure to filter specific fields. In addition, the IID generation module is created to fill up the left bits behind the prefix, and all related codes are improved to support IPv6.

## ⚠️ Warning on Threads
The xmap CLI offers the ability to set the number of sending threads with `-T (--sender-threads=num)`. A thread for receiving packets and for monitoring scan progress are also created, so the number of threads xmap requires is `2 + T` where T is the number of threads you set (1 by default). 

As a general rule, we recommend sticking to <= 8 sending threads, since the ZMap team have found performance plateaus after this point. Additionally, using very large thread counts (> 32) will *not* increase scan performance and could lead to you encountering packet sending issues or encountering packet drop leading to inaccurate scan results. 

To be clear, there is zero benefit in creating more threads than you have cores on your machine. The sending threads are all sending as fast as possible and increasing threads over core count will lead to core contention. 

> [!TIP]
> As with scanning rate, we recommend starting with less and increasing as needed to ensure your scans are accurate and you minimize host and network strain.

## Running Your First Scan

Let's start your first scan. We're going to send a `ICMP Echo` packet to all IP's in the subnet `2408:8459::/32/32-64` with a packet send rate of 128 packets per second. The last 64 bits (Interface Identifier, IID) of the IPv6 addresses will be randomly generated. If there's anything running on that IP address and it is reachable, we should get an `ICMP Echo Reply` packet in response. This indicates that the target host is active and responsive to ICMP requests.

Run the following command:
```shell
sudo xmap -x 64 -R 128 2408:8459::/32
```

Due to the vast number of IPv6 addresses, you will see the following output:
```shell

 0:05 0% (1 years left); send: 648 128 p/s 94.0 Kb/s (129 p/s 94.8 Kb/s avg); recv: 0 0 p/s (0 p/s avg); drops: 0 p/s (0 p/s avg); hitrate: 0.00%
 0:06 0% (1 years left); send: 776 128 p/s 94.0 Kb/s (128 p/s 94.6 Kb/s avg); recv: 0 0 p/s (0 p/s avg); drops: 0 p/s (0 p/s avg); hitrate: 0.00%
 0:07 0% (1 years left); send: 904 128 p/s 94.0 Kb/s (128 p/s 94.5 Kb/s avg); recv: 0 0 p/s (0 p/s avg); drops: 0 p/s (0 p/s avg); hitrate: 0.00%
 0:08 0% (1 years left); send: 1032 128 p/s 94.0 Kb/s (128 p/s 94.5 Kb/s avg); recv: 0 0 p/s (0 p/s avg); drops: 0 p/s (0 p/s avg); hitrate: 0.00%
 0:09 0% (1 years left); send: 1160 128 p/s 94.0 Kb/s (128 p/s 94.4 Kb/s avg); recv: 0 0 p/s (0 p/s avg); drops: 0 p/s (0 p/s avg); hitrate: 0.00%

```

You can solve this problem by increasing the number of packets sent per second:
```shell
sudo xmap -R 128000 --output-filter="(repeat = 0 || repeat = 1)" -x 64 2408:8459::/32
```
Besides, since there are relatively few packets with the `success` field value of 1 in ICMP Echo Reply, you also need to add `--output-filter="(success = 0 || success = 1)"` to quickly see the result output:
```shell

2408:8459:d0d0:a87c::1
2408:8459:3020:3338::1
2408:8459:5a50:4fba::1
2408:8459:6260:75ac::1
2408:8459:1660:a7::1
2408:8459:a40:5c4::1
2408:8459:5665:9e9::1
2408:8459:20:6c6c::1
2408:8459:5a54:f673::1
2408:8459:4665:d702::1
2408:8459:4a6b:130d::1
2408:8459:4262:a95c::1
2408:8459:3e5d:f238::1
2408:8459:4a61:dfe5::1
2408:8459:5e50:23d0::1
2408:8459:4253:7e85::1
 0:01 0%; send: 64295 64.3 Kp/s 46.10 Mb/s (62.5 Kp/s 44.83 Mb/s avg); recv: 343 343 p/s (333 p/s avg); drops: 0 p/s (0 p/s avg); hitrate: 0.53%

```

We can see 2 types of output here: 
1.  IP's that responded to our `ICMP Echo` packet
2.  Detailed scan status printed every second

We did say "output similar to" and that brings up a key point, your results may vary slightly. Internet-reachable hosts can go on/offline in-between scans and your hardware might be faster/slower than what we're running on.

> [!TIP]
>
> 	XMap is pretty good about telling you about any issues it encounters. Some common ones include:
> 
>	If you run the above command by remotely controlling the server via the SSH protocol, you are likely to get the same result as ours. However, if you are running XMap on a virtual machine, you may encounter issues with not receiving packets. To help you resolve this issue, please refer to the [Virtual Machine Configuration](link).

It's nice to have all output in one screen, but you might want to separate IP/Port hits and status info.

### Output
The `-o` or `--output-file` flag allows us to specify where we'd like IP/Port pair hits to go. Try using the `-o` flag like this:
```shell
sudo zmap -p 80 -o "output.csv" -r 128 171.67.70.0/23
```
