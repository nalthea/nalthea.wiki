# intro

myDFIR is a youtube channel run by a guy named steven who talks a lot about getting experience to become a SOC analyst. listen, if you're reading this, then i imagine you're thinking about hiring me, which means you have seen a lot of people in my position, which means you have definitely seen this guy's handiwork before, even if you've never heard his name. 

anyway, he has a series called the 30-day SOC challenge, and it's exactly what it sounds like: 30 days of setting up a "home" (cloud) lab environment and using it to test all kinds of SOC practical experience. i'll be documenting each day below with a link to the corresponding video, as well as any stray thoughts i have. 

## [How To Create a Logical Diagram | Day 1](https://youtu.be/VAE3aVZi0Go?si=y8DetWCOmqhAAlS_)

network diagrams might be one of those things i've read one million of but never had the call to make one myself. even in the labs in SEC504 or SEC401, the network diagrams were things that were provided that you had to decipher. i mostly just went along with the video; it's not like i have much to add here. one thing is curious to me: he said the C2 server would be hosted on vultr, but it isn't displayed that way in the diagram. presumably that's for two reasons: 1) it's not in the VPC that the rest of the servers are, and 2) a real c2 server wouldn't be hosted on the same cloud...or maybe it would but that would just be a random coincidence. so this diagram isn't exactly what will actually be happening, it's more like what we're trying to simulate. the other thing is the redundancy of the network info inside the vpc: the first line gives you all the information explicitly, the second line all the information implicitly, and the third line very little information. is that faster for an observer? i would understand giving the ip ranges, that's a bit easier to conceptualize. you know what, this kind of information presentation is probably way way more useful for larger, more complex networks. for this dinky little vpc, though, it seems repetitive. anyway, here's my diagram:

![image](https://github.com/user-attachments/assets/92776e65-9436-4966-a912-a21acaccc716)

## [ELK Stack Introduction | Day 2](https://youtu.be/4AwBhXAW90Q?si=5jdE3abFeGegi_zG)

this video is only informational, so in place of a sc of the finished product, here are my notes: 
* elasticsearch, logstash, kibana  
  * the elk stack is the center of elastic's...stack

* elasticsearch is a database to store logs  
  * esql: elasticsearch query language  
  * can use RESTful APIs and JSON or a web interface using Kibana

* logstash collects telemetry and feeds it to elasticsearch  
  * beats can collect telemetry:
    * filebeat – logs  
    * metricbeat – metrics  
    * packetbeat – network data  
    * winlogbeat – Windows events  
    * auditbeat – audit data  
    * heartbeat – uptime
  * these are made by elastic, they are lightweight and single-purpose  
  * elastic agent can also collect telemetry  
    * weightier because it’s a single agent per host instead of a different beat for each type of data  
  * logstash can parse by fields with pre-made or custom parsers

* kibana  
  * web console for searching through elasticsearch DBs  
  * lots of features: ML, alerting, queries, visualizations, reports, and alerts

* splunk equivalents:  
  * elasticsearch = indexer / search head  
  * logstash = heavy forwarder  
  * kibana = web GUI (duh)  
  * beats / agent = universal forwarder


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

## [Kibana Setup Tutorial | Day 3](https://youtu.be/tXwMoBbrkYw?si=Rdc9kiDk5AwuHEqp)

![image](https://github.com/user-attachments/assets/adecf167-60c4-4b74-bad5-06f503999452)

![image](https://github.com/user-attachments/assets/275968b3-914f-4cb9-8149-6ed13d6e65ee)

![image](https://github.com/user-attachments/assets/9e6253d1-3135-42ae-924d-dd420090e762)
>ip censored 

![image](https://github.com/user-attachments/assets/678ebe5f-23ce-4a9d-974a-8b981ba0d96a)

![image](https://github.com/user-attachments/assets/40fa86b7-7cde-4db6-a1da-6a599a05f21f)

![image](https://github.com/user-attachments/assets/38e90669-cf42-4d63-bb3b-c259b8e88d1e)
![image](https://github.com/user-attachments/assets/f9bfd1be-bbb9-429f-8403-3fde7b1a8da9)
>couple of firewall rules and we are in there. yes: i know the port rules do not follow the principle of least privilege. i'm simply being lazy.

![image](https://github.com/user-attachments/assets/6fbfc995-304b-4c01-8688-da8669c188a4)
>i don't think i've ever seen 2fa via terminal. that's cool.

![image](https://github.com/user-attachments/assets/6465bed8-c3dd-4881-a102-41e62a31776f)
>okay now we're actually in

![image](https://github.com/user-attachments/assets/98c05cd4-0e5c-4b69-a1d5-4e8c579970d5)
>when i opened this page, i actually didn't see this error at first (it was off to the side, they changed the layout since the video). instead, i saw a "you don't have privilege" alert which really threw me off--i thought i was the superuser

![image](https://github.com/user-attachments/assets/8d20674e-30b9-4cc4-af41-0cba8c8b2ef1)
>that's right folks she ran the bin/kibana-encryption-keys command

![image](https://github.com/user-attachments/assets/d33ea3b4-4079-4b6e-abc1-d28fd7b8feaf)
>and after adding the keys, no more privilege problems. perfect

## [Windows Server 2022 Installation | Day 5](https://youtu.be/nBlCuLMq-zA?si=MnGvVR_1PWEIb9fy)

![image](https://github.com/user-attachments/assets/20d4475a-0616-4913-b9d9-b15493dff87f)
>so, server started but not added to the vpc. but why? like, i understand that removing the server from the vpc is safer. but why have me draw a diagram at first that was wrong? this doesn't feel like an adaptation to a new problem, this feels like i was given intentionally incorrect information that led me to believe something wrong. whatever i'm just salty because i've been working on tryhackme and running into crazy bugs that prevent me from continuing, but we persevere i guess. 

![image](https://github.com/user-attachments/assets/0251d463-edee-47a3-a0b6-e4f567a6f76f)
>super easy! and i've never used the actual remote desktop app on windows, so again another new fun thing. 

## [Elastic Agent and Fleet Server Introduction | Day 6](https://youtu.be/0WklP6ZsP1g?si=vCw9b8VPpHrqqUpK)
another informational video (steven really wanted to hit that round number of 30 days for this one). here are my notes:
* 3 options for configuring agents deployed on many machines:
  * manually configure
    * why would you ever do this 
  * use group policy
    * this is what i'm more familiar with as an azure user
  * fleet-managed
    * this is what we'll be doing here, i imagine
* the elastic agent
  * can be installed standalone or as a fleet managed
  * recapping agent vs. beat
* fleet server
  * connects elastic agent to a "fleet" allowing you to update the agents as a policy
* this was a non-video lmao he was just recapping things we already talked about. steven you realllllly wanted it to be 30 days hahaha
