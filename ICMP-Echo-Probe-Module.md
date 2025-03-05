We equip XMap with various probe modules. Run the command `xmap --list-probe-modules`, and you will get the following output:
```shell
Probe-modules (IPv6):
udp
dnsx
dnsa
dnsae
dnsan
dnsane
dnsane16
dnsai
dnsaie
dnsap
dnsape
dnsaf
dnsafe
tcp_syn
icmp_echo
icmp_echo_gw
icmp_echo_tmxd
Probe-modules (IPv4):
udp
dns
dnsr
dnsx
dnsf
dnsz
dnss
dnsv
dnsa
dnsae
dnsan
dnsane
dnsane16
dnsai
dnsaie
dnsap
dnsape
dnsaf
dnsafe
tcp_scan
tcp_syn
icmp_echo
```

XMap performs ICMP Echo request scans by default (the default value for the `-M` option is `icmp_echo`), which an ICMP echo request packet is sent to each host and the type of ICMP response received in reply is denoted.


