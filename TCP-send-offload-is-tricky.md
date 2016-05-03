For heavy duty network traffic, TCP Sending Offload(TSO) can be a big boost in performance as it frees up valuable CPU resources. But it can also be tricky and cause some unexpected results.

When I was working on a kernel video streaming engine, where performance was a critical measure, TSO was a on the todo-list for a long. And indeed, after I implemented it and measured it, we were not disappointed.

Fast forward a few years and I was working on a distributed networking OS infrastructure(IOS-XE), somebody come to me for an IPC issue. We have a customer who use our router as broadband access gateway. Whenever an end user login, it would create a session on the gateway, and each session would report its statistics periodically.  When we create tens of thousands of broadband access sessions, sometimes the stats update appears to be missing. Feature developers quickly checked from feature side and the suspicion was on the infrastructure. We do have a home grown IPC infrastructure, which has been there, serving its duties faithfully for a couple of years, without any issue observed. But it could be just yet another day-1 issue got exposed due to excessive stress. 

For next couple of days I focused on the IPC code. I read the code to understand what it supposed to behave, I turned on the log and checked them, I added debugging logs into the code to verify a few suspected cases, I even dug to out event library to see if it was dropping events. All turned to be negative.

