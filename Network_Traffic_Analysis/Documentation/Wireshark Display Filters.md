Wireshark Display Filters

1\. DNS Traffic

* dns

2\. TCP Traffic

* tcp

3\. UDP Traffic

* udp

4\. ICMP Traffic

* icmp

5\. HTTP Traffic

* http

6\. HTTPS/TLS Traffic

* tls

7\. TCP Three-Way Handshake – Initial SYN

* tcp.flags.syn \== 1 && tcp.flags.ack \== 0

8\. TCP SYN Packets

* tcp.flags.syn \== 1

9\. TCP Retransmissions

* tcp.analysis.retransmission

10\. Specific IP Address

* ip.addr \== 192.168.1.105

11\. RDP Traffic

* tcp.port \== 3389

12\. TCP Reset Packets

* tcp.flags.reset \== 1

