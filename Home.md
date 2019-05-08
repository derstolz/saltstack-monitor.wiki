Saltstack master is a server that is waiting for connections from his minion(s). Before they can communicate, master should accept the minion's key and authorize it. After key-pairing, communication becomes encrypted and the minion starts to wait for the command to run.

web-monitor lifecycle:
1. Master asks its minion(s) to collect nginx/apache2 logs, analyze them using 'threat-markers' and return a list of json objects. Each json contains:
   1. "source" - source IP address
   2. "date" - request date
   3. "request" - request record, 'as is'
   4. "response" - response from server
   5. "useragent" - user-agent which was used in this request
   6. "is_suspicious" - boolean flag indicating that the request was caught by the minion's threat filter
2. Minion responds with a list of events. 

Master collects them and takes only those with 'is_suspicious' flag set to true.

3. Master prints a report about its minion(s) with the following info:
<div align="center">
<b>Host</b>: up or down

<b>Threat level</b>: can be UNKNOWN / GREEN / YELLOW / RED / CRITICAL

CRITICAL means that your server had a heavy load in the given timeframe. If you requested a short timeframe, then it means that your server is probably under the siege.

RED and YELLOW indicate that the server had a lot of suspicious traffic but still not enough to mark it as CRITICAL.

GREEN means that the host is reachable and responds with a low number of events.

UNKNOWN means that your host is unreachable or your minion can not report back for some reason.

<b>Total number of events</b>

<b>Unique IP addresses</b>

<b>Aggressive IP addresses, which are more active than the others.</b>
</div>

web-monitor lifecycle:
1. Ask minion for events:
![](https://i.imgur.com/PgDKb9A.jpg)

2. If minion is available it responds with generated events:
![](https://i.imgur.com/3oVpbzK.jpg)

3. Master prints a report based on the received events. Use --push to block the most active IP addresses from those events:
![](https://i.imgur.com/tGzU2aj.jpg)


You can control a number of minions from the same master:
![](https://i.imgur.com/vNpmiU4.jpg)