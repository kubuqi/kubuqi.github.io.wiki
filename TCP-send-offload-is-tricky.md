For heavy duty network traffic, TCP Sending Offload(TSO) can be a big boost in performance as it frees up valuable CPU resources. But it can also be tricky and cause some unexpected results.

# The Issue

When I was working on a kernel video streaming engine, where performance was a critical measure, TSO was a on the todo-list for a long. And indeed, after I implemented it and measured it, we were not disappointed.

Fast forward a few years and I was working on a distributed networking OS infrastructure(IOS-XE), somebody come to me for an IPC issue. We have a customer who use our router as broadband access gateway. Whenever an end user login, it would create a session on the gateway, and each session would report its statistics periodically.  When we create tens of thousands of broadband access sessions, sometimes the stats update appears to be missing. Feature developers quickly checked from feature side and the suspicion was on the infrastructure. We do have a home grown IPC infrastructure, which has been there, serving its duties faithfully for a couple of years, without any issue observed. But it could be just yet another day-1 issue got exposed due to excessive stress. 

For next couple of days I focused on the IPC code. I read the code to understand what it supposed to behave, I turned on the log and checked them, I added debugging logs into the code to verify a few suspected cases, I even dug to out event library to see if it was dropping events. Adding more code to force flushing the buffer in IPC layer, it still happened. All turned to be negative, it just appeared that for some unknown reason, the sending side stopped, and the TCP socket can not be written anymore.

At this stage I was pretty sure something went wrong with the TCP layer, but what & how exactly was still unknown. Somehow I thought of bring up the tcpdump to check the traffic. Even though it was inside the same box, the IPC actually went through the tcp/ip stack, therefore I should be able to capture it.

#TCPDUMP Time

I reproduced the issue and captured the traffic going over our internal links,  and dig into it. Then it is obvious that the sending side was not re-transmitting a missed tcp segment. With this segment missing, the following send actions pushed the send window boundary up, and eventually the send window would became full, and we stuck there. Eventually the re-transmitting timed out and we closed the connection, which is about 900 seconds later.


#ethtool time

To nail down the cause of this missing re-transmission, I searched git and scanned over changelog of net/ipv4/tcp_output.c <http://git.kernel.org/?p=linux/kernel/git/stable/linux-stable.git;a=blob;f=net/ipv4/tcp_output.c;h=50788d67bdb778c02621a9ea23788888b6bb7d12;hb=50788d67bdb778c02621a9ea23788888b6bb7d12>  but saw no obvious patches. Then I played with ethtool to tune the e1000 and think I might be seeing some changes here. I was unable to reproduce the issue, after I turn off all hardware offload tcp options. This makes me think TSO on e1000e_1.2.8(released in 2010-06-23) might be not working as expected, however I didn’t checked the changelog for latest e1000 driver(1.9.5 released in 2011-12-15).

Detailed analysis from ethtool tuning:
With my private image to retransmit stats from timer, and issu reproduced several time, I saw default setting was same my 1001 box with 2.6.32:
[harddisk/luzhan]$ ./ethtool -k eth2
Offload parameters for eth2:
rx-checksumming: on
tx-checksumming: on
scatter-gather: on
tcp segmentation offload: on
udp fragmentation offload: off
generic segmentation offload: on
[/harddisk/luzhan]$


Netstat report was not pretty in TCP stats:
[/]$ netstat -s
…
Tcp:
    706 active connections openings
    31 passive connection openings
    0 failed connection attempts
    40 connection resets received
    18 connections established
    12287805 segments received
    13565555 segments send out
    **13445 segments retransmited**	<- 1 pak among 1000 got retransmitted, is less than ideal given EOBC connection from FP to RP.
    0 bad segments received.
40 resets sent
…

When I turned off all offload options, I was unable to reproduce the issue, and netstat result looks much better:
[/harddisk/tracelogs]$ /harddisk/luke/ethtool-x86_64 -k eth0
Offload parameters for eth0:
rx-checksumming: on
tx-checksumming: off
scatter-gather: off
tcp segmentation offload: off
udp fragmentation offload: off
generic segmentation offload: off
[harddisk/tracelogs]$ netstat -s
…
Tcp:
    53 active connections openings
    9 passive connection openings
    0 failed connection attempts
    0 connection resets received
    18 connections established
    1204123 segments received
    2976126 segments send out
    **3 segments retransmited**		<- Only 3 retransmitts, which was there before I tune the NIC.
    0 bad segments received.
    0 resets sent
…
[/harddisk/tracelogs]$

To double confirm, I used nuttcp to put stress on the tcp/ip stack, and with default setting, I saw the tcp throughput indeed dropped to zero after some time, and netstats revealed retransmition issue as well. When I turned off TSO, then things would became peaceful and the numbers looked good.

#The Fix
At this stage it is obvious that the TCP Send Offload have a compatibility issue between e1000e_1.2.8 and 2.6.32. We simply upgraded the e1000 driver. And because for this internal IPC, traffic is not heavy, we turned off TSO so as to sleep well at night.


