Saltstack master is a server that is waiting for the connections from his minion(s). Before they can communicate - master should accept a minion key and authorize them. After key-pairing, communication is becoming encrypted and a minion is starting to wait for the command to run.

minion lifecycle:

a) Master is asking his minion(s) to collect nginx/apache2 logs, analyze them for the 'threat-markers' and return a list of json objects. 
Each json is containing:
1. "source" - source IP address
2. "date" - request date
3. "request" - request record, 'as is'
4. "response" - response from server
5. "useragent" - user-agent which was used in this request
6. "is_suspicious" - flag that indicates that request was matched by the minion's threat filter
b) Minion is responding with a list of events. 

master lifecycle:

a) Master will collect them and take only those who have 'is_suspicious' flag set to true.

b) Master will print a report about his minion(s) with following info:
<div align="center">
<b>Host</b>: up or down

<b>Threat level</b>: can be UNKNOWN / GREEN / YELLOW / RED / CRITICAL

CRITICAL means that your server had a heavy load in his last time. If you requested a short period of time, then it means that your server is probably under the siege.

RED and YELLOW indicates that server has a lot of suspicious traffic but still not enough to mark is as CRITICAL.

GREEN means that host is reachable and responding with a low number of events.

UNKNOWN means that your host is unreachable or your minion can not report back because of any reason.

<b>Total number of events</b>
All events collected by the master
<b>Unique IP addresses</b>
Unique and marked IP addresses.
<b>Aggressive IP addresses
Those is more active then others. An address is marked as aggressive if he has more then 100 hits</b>
</div>

web-monitor lifecycle:
1. Ask minion for events:
![](https://i.imgur.com/PgDKb9A.jpg)

2. If minion is available he will respond with generated events:
![](https://i.imgur.com/3oVpbzK.jpg)

3. Master will print a report based on the received events. Use --push to block the most active IP addresses from those events:
![](https://i.imgur.com/tGzU2aj.jpg)


You can control a number of minions from the same master:
![](https://i.imgur.com/vNpmiU4.jpg)