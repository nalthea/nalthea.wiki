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

## [Elasticsearch Setup Tutorial | Day 3](https://youtu.be/ypXARA5Uk4I?si=ROAalX7hzDnTndTb)

setting up eleasticsearch. i've done this before for integration with wazuh, the only difference being i did it on digitalocean and not vultr. i'm gonna guess it works almost exactly the same way. 

![image](https://github.com/user-attachments/assets/551ca3bd-8f28-418d-82b7-a40d4405728e)
> first step of course is to make the vpc. in the video, he uses vultr's vpc 2.0, but if you try to make one now it flashes that they are discontinuing vpc 2.0 and are migrating all of those features back into their original vpc feature. how exhausting. anyway, i'm making an og vpc for this reason. i don't think it will matter even one tiny bit. side note, god it must sting to be a new jerseyite and see your proud state submissed to the devouring god of new york. that's the empire state for ya baby.


![image](https://github.com/user-attachments/assets/8318b957-8a76-4fb7-a7de-67575947cde9)
>oh, you recommend using the automatic ip range generator, vultr? i guess i like to live dangerously. anyway gotta make sure the ip range actually matches what my network diagram said it would be. 

![image](https://github.com/user-attachments/assets/4b8578c8-fd8d-41ab-83cd-c8788068cdab)
>this is a bizarre new interface that i haven't seen on any other cloud provider. instead of being able to configure the machine just by, you know, picking the things you want, you have to search through all these available "plans," each of which is an individual vm with different hardware setting preconfigured. i can't think of why anyone would possibly want this. is this even easier for vultr than just spinning up new vms? are these vms already running? if that's the case, you should have this list hidden and let me choose what i want then match me to a machine, not force me to literally scroll through a million different hardware configs to find the one i want. 

![image](https://github.com/user-attachments/assets/1b8a7d9c-d32e-4f23-8456-ef9178ff929a)
>okay i get the filtering feature. i suppose it's not any less efficient than the other gui, it just seems less intuitive. whatever, machine chosen.

![image](https://github.com/user-attachments/assets/54babf7b-082e-4de8-8ee0-96c2daefddac)
>i'm in the mainframe. hack the planet etc.

![image](https://github.com/user-attachments/assets/9177ff3a-dd10-4471-9500-cbfe1ca94ea3)
>not gonna let you see my firewall rules you sillies but i do have one so don't even try it and by "it" i mean log into this server that has absolutely nothing on it and almost certainly doesn't exist by the time you're reading this.

![image](https://github.com/user-attachments/assets/8d5b9ec2-7824-43f5-ac54-ad9d3cff2950)
>hey wanna hear a joke i just came up with? query=$(systemctl status refrigerator.service); TRY CATCH. i'm sure if you're actually good at bash you could come up with a better version. anyway day done.




