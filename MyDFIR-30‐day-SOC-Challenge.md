# intro

myDFIR is a youtube channel run by a guy named steven who talks a lot about getting experience to become a SOC analyst. listen, if you're reading this, then i imagine you're thinking about hiring me, which means you have seen a lot of people in my position, which means you have definitely seen this guy's handiwork before, even if you've never heard his name. 

anyway, he has a series called the 30-day SOC challenge, and it's exactly what it sounds like: 30 days of setting up a "home" (cloud) lab environment and using it to test all kinds of SOC practical experience. i'll be documenting each day below with a link to the corresponding video, as well as any stray thoughts i have. 

## [How To Create a Logical Diagram | Day 1](https://youtu.be/VAE3aVZi0Go?si=y8DetWCOmqhAAlS_)

network diagrams might be one of those things i've read one million of but never had the call to make one myself. even in the labs in SEC504 or SEC401, the network diagrams were things that were provided that you had to decipher. i mostly just went along with the video; it's not like i have much to add here. one thing is curious to me: he said the C2 server would be hosted on vultr, but it isn't displayed that way in the diagram. presumably that's for two reasons: 1) it's not in the VPC that the rest of the servers are, and 2) a real c2 server wouldn't be hosted on the same cloud...or maybe it would but that would just be a random coincidence. so this diagram isn't exactly what will actually be happening, it's more like what we're trying to simulate. the other thing is the redundancy of the network info inside the vpc: the first line gives you all the information explicitly, the second line all the information implicitly, and the third line very little information. is that faster for an observer? i would understand giving the ip ranges, that's a bit easier to conceptualize. you know what, this kind of information presentation is probably way way more useful for larger, more complex networks. for this dinky little vpc, though, it seems repetitive. anyway, here's my diagram:

![image](https://github.com/user-attachments/assets/92776e65-9436-4966-a912-a21acaccc716)

## [ELK Stack Introduction | Day 2](https://youtu.be/4AwBhXAW90Q?si=5jdE3abFeGegi_zG)

this video is only informational, so in place of a sc of the finished product, here are my notes: 
* elasticsearch, logstash, kibana
* * the elk stack is the center of elastic's...stack
* elasticsearch is a database to store logs
* * esql: elasticsearch query language
* * can use RESTful apis and json or a web interface using kibana
* logstash collects telemetry and feeds it to elasticsearch
* * beats can collect telemetry: file beat - logs, metric beat - metrics, packet beat - network data, winlog beat - windows events, audit beat - audit data, heartbeat beat - uptime
* * these are made by elastic, they are lightweight and single-purpose
* * elastic agent can also collect telemetry, weightier bc it's a single agent per host instead of a different beat for each type of data
* * logstash can parse by fields with pre-made or custom parsers
* kibana
* * webconsole for searching through elasticsearch dbs
* * lots of features: ML, alerting, queries, visualizations, reports and alerts
* splunk equivalents: elasticsearch = indexer/search head, logstash = heavy forwarder, kibana = web gui (duh), beats/agent = universal forwarder
