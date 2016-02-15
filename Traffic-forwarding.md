# **Traffic forwarding**

To make the traffic available to OpenNOP it has to be redirected from the Linux kernel to the user-space where the daemon runs. This has been implemented with a packets queue by using the libnetfilter-queue library.

OpenNOP-SoloWAN has been mainly tested using iptables for the redirection task. It allows to specify a libnetfilter-queue (NFQUEUE) as the destination target in order to delegate the process of network packets to a userspace program. In userspace, opennopd uses libnetfilter_queue to connect to queue 0 and get the traffic from kernel. 

***

See below some examples of iptables commands to select the traffic to be forwarded to OpenNOP Daemons when they are located in the middle of the network:

* Redirect ALL the TCP traffic:

 `iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass -p TCP`


* Redirect only the HTTP traffic:

 `iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --sport 80`

 `iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --dport 80`


* Redirect FTP control traffic:

 `iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --sport 21`

 `iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --dport 21`


* Redirect a range of TCP ports:

 `iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --sport 8000:8999`

 `iptables -A FORWARD -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --dport 8000:8999`

***

Otherwise, if OpenNOP Daemons are located in the ends of the network, see below the next example with iptables commands:

* Redirect only the HTTP traffic (client side):

 `iptables -A OUTPUT -t mangle -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --dport 80`

 `iptables -A PREROUTING -t mangle -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --sport 80`


* Redirect only the HTTP traffic (server side):

 `iptables -A PREROUTING -t mangle -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --dport 80`

 `iptables -A OUTPUT -t mangle -j NFQUEUE --queue-num 0 --queue-bypass -p TCP --sport 80`

***

Note: OpenNOP-SoloWAN only works with TCP traffic.

Note: Originally OpenNOP used a kernel module to do the redirection task. That module is not included in OpenNOP-SoloWAN and has not been extensively tested, although no change made should prevent it from working.