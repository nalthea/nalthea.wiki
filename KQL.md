# KC7

## Introduction

this page contains information about my work on KC7, a free online tryhackme-style site that focuses on using kusto query language in a way that mirrors SIEMs like azure sentinel.

### FAQ

#### Q: where can i find kc7?
**A:** kc7cyber.com -- although i am not sure i recommend it generally. its approach to teaching is somewhat scattershot, and although it's useful to learn kql, i've found it starts to deviate and include questions relating to OSINT or MITRE that are poorly executed. i have more thoughts on the state of cybersecurity education in general, and a once the blog post exists i'll link it riiiiight...[here](nothingtoseehere.com)

#### Q: how is this page ordered?
**A:** each heading introduces a new scenario. these are all available at kc7cyber.com/modules. *note: i didn't begin documenting this until section 4 of the module a scandal in valdoria, so the first post jumps in there.*

#### Q: i can't follow what you're doing!
**A:** this isn't meant to be a walkthrough of kc7 or a how-to on how to use KQL; instead, i'm documenting my personal journey learning kusto. each screenshot shows the question i was asked and the queries i used to answer it, but usually it DOESN'T include the results of that query. i also don't include every question because some of them are trivial. usually, the screenshot explains itself, but i have included some occasional musings.  

---

## a scandal in valdoria

![image](https://github.com/user-attachments/assets/f9faec83-6f03-4c99-abc9-98b9c9cf7578)  

![image](https://github.com/user-attachments/assets/3f9c48f6-1eea-4ecb-8be7-e0e1026c4d28)  

![image](https://github.com/user-attachments/assets/7a0d27c6-a413-4d5f-b18b-30fabab879e7)  

![image](https://github.com/user-attachments/assets/f8b2ded2-e110-4e34-955f-5b68970d598c)  

![image](https://github.com/user-attachments/assets/e1c6ccb7-f37f-4fed-b749-0c5b0d0aedc2)  
*i want to narrow my search for discovery commands to after the initial c&c process ran. i need to do some research on kusto syntax to figure out how to cast to datetime.*  

![image](https://github.com/user-attachments/assets/47d118bd-67d3-4254-87ae-5b1e97b711a8)  
*easy to do, but this isn't the right direction. i don't see any discovery commands like whoami being run.*  

![image](https://github.com/user-attachments/assets/cc20b975-cba0-45d2-bf7b-56297560ef8e)  
*turns out the discovery commands were run before the plink process, which makes sense. plink isn't for interactive terminal work, it runs automated processes. the malicious macros on the .docx file would have established the initial c&c and plink is more like the payload. on a smaller note, each of these discovery commands are separated by several minutes. i wonder if that's realistic.*  

![image](https://github.com/user-attachments/assets/0c833379-6ab6-4861-bd54-9291cae27085)  

![image](https://github.com/user-attachments/assets/6c605bcb-1a62-43a5-abcd-b27f7f362403)  

![image](https://github.com/user-attachments/assets/ea0636a5-0fae-47ca-83bf-59cd2896bcf9)  

![image](https://github.com/user-attachments/assets/40ea9b38-127e-497a-8572-ab94bbb6f55a)  
*wow, a useful error message. kusto is kinda goated for that*  

![image](https://github.com/user-attachments/assets/c0b3996e-e6b0-45a2-9a0f-ec3918b85aaf)  

![image](https://github.com/user-attachments/assets/6322c3cd-6b2a-409d-a9dd-559e82b07c4a)  

![image](https://github.com/user-attachments/assets/9c091ca6-3274-419c-99e4-d43bfd2071e4)  

---

## [jojo's hospital](https://kc7cyber.com/go/JOJO)

![image](https://github.com/user-attachments/assets/040ac055-f683-4a4c-b5c5-e2ca36c72f25)

![image](https://github.com/user-attachments/assets/8d1185d0-3205-49a8-a62c-4e25282e219a)

![image](https://github.com/user-attachments/assets/151a87c6-2934-455e-97df-23612bb24639)

![image](https://github.com/user-attachments/assets/78c088f7-3caa-40a9-9b81-bbb5fcf5f313)

![image](https://github.com/user-attachments/assets/f0423f9d-e1f6-4d8d-ac6a-ea63d332f931)

![image](https://github.com/user-attachments/assets/1b41359f-5cd4-487c-9c57-86cfec9388f3)

![image](https://github.com/user-attachments/assets/e6c7b89a-78ff-4ec5-a3c1-ad321106148f)

![image](https://github.com/user-attachments/assets/d989066c-1fb4-4448-828a-a74cd0bc8361)

![image](https://github.com/user-attachments/assets/99af7f53-4a82-462b-81be-f5835975e5e3)

![image](https://github.com/user-attachments/assets/733c5748-6df3-4082-84aa-eddb3c6b27e0)

![image](https://github.com/user-attachments/assets/99913ecd-01e6-4e76-8945-bce4702d8c88)
*decided to do some simple let statements to speed things up. it took a couple tries to get the syntax right, but it's satisfying to have a scalable command.*

![image](https://github.com/user-attachments/assets/27b3da17-e0f4-47f5-95d4-f8e9538c049f)

![image](https://github.com/user-attachments/assets/6823c9b8-b622-4abf-824c-4695d52d813f)
*classic threat actor tpp. go to the website you want to hack and search "how do i hack this website." pretty sure that's how heartbleed worked*

![image](https://github.com/user-attachments/assets/02e765cf-7743-4926-897f-83abea3c20b4)

![image](https://github.com/user-attachments/assets/365a9a2b-3a12-486b-b008-ad4f934b163c)

![image](https://github.com/user-attachments/assets/cccc6628-1796-4148-8008-f3e405b349a4)

![image](https://github.com/user-attachments/assets/3cff3b22-3afc-4d01-99f4-eeef0461f61d)

![image](https://github.com/user-attachments/assets/97f33945-73ab-498f-a25c-d21009b4d2eb)

![image](https://github.com/user-attachments/assets/857c7d42-65dd-47a9-ae7c-87795f07285a)
*not to nitpick every element of this silly little scenario, but why would the attackers continue to use their fake restaurant name in these files instead of using the real name? maybe they don't wanna get sued for intellectual property infringement*

![image](https://github.com/user-attachments/assets/ca5af746-db91-4efe-ae37-dc0b38b1705b)

![image](https://github.com/user-attachments/assets/1e90586f-52e1-4690-97e8-eb032b9cb485)
*the questions often ask me to do something in a way that just feels stupid. why would i sort through every single process event when i know the name of the file?*

![image](https://github.com/user-attachments/assets/a7b4ff31-e2c1-4283-8f58-c9b14d861056)

![image](https://github.com/user-attachments/assets/7333e1dc-964c-4e52-b451-3ad13c477c41)

![image](https://github.com/user-attachments/assets/deaf2a56-9ab5-4def-aee8-394bde5d9d0e)

![image](https://github.com/user-attachments/assets/4da5d93b-1108-4f1f-8900-f1abcf17796a)

![image](https://github.com/user-attachments/assets/b8dd27a8-b4fb-4f99-bce2-4cdbbe4564f4)

![image](https://github.com/user-attachments/assets/6852a6d1-e300-4c8d-8db2-aa6ed98c0409)
*guessed it would be a .txt file*

![image](https://github.com/user-attachments/assets/c150f9bc-0931-474b-bdb9-92d848acd19c)

---

## azure crest hospital 

![image](https://github.com/user-attachments/assets/d84c855a-2594-4ce9-8356-9b9686da041b)

![image](https://github.com/user-attachments/assets/cbf8df32-3c7d-40e8-af69-27808efbe548)

![image](https://github.com/user-attachments/assets/c9ab5a1d-4bef-46de-a2ae-c16bb7b7694c)

![image](https://github.com/user-attachments/assets/6c10f121-d5a3-4004-a112-4febf2c77c32)

![image](https://github.com/user-attachments/assets/3b9da00e-e20a-44b3-a3b2-da50f0742797)

![image](https://github.com/user-attachments/assets/c31abc85-d2b8-4257-a01d-3b19bd3e3866)

![image](https://github.com/user-attachments/assets/5746ff4f-51cf-413f-9f81-82468abf4d33)

![image](https://github.com/user-attachments/assets/ffc9ec3f-fec2-4b3b-beba-b22b19201cbc)

![image](https://github.com/user-attachments/assets/2150867b-878c-403d-b04c-3e833d5b79ac)

![image](https://github.com/user-attachments/assets/2d9426ea-7699-45f1-87e1-b636c602a8fb)

![image](https://github.com/user-attachments/assets/51b492fc-ba4b-44cc-ac30-ff2e64585225)

![image](https://github.com/user-attachments/assets/c8ed2775-1102-46f5-848a-9f97e43085d6)

![image](https://github.com/user-attachments/assets/84ac3898-ad27-457f-99a7-2daa84eb2df9)

![image](https://github.com/user-attachments/assets/d0293f6f-0a18-4e9f-a139-5070384599a7)

![image](https://github.com/user-attachments/assets/a6b73c49-01cf-479e-9329-e0b61d7f8a22)

![image](https://github.com/user-attachments/assets/952983e1-45b9-449c-9790-e4f3f8c908e5)
*i don't know why it surprises me that there's things like url parsers built in to kql, but wow that's useful*

![image](https://github.com/user-attachments/assets/c9428f36-b8fe-43ec-8ccd-9fc911b43159)

![image](https://github.com/user-attachments/assets/fffaace5-a7cd-4629-8b16-ed7c6588e611)

![image](https://github.com/user-attachments/assets/21ec57dc-83a3-43af-a547-ca6d3f08d745)

![image](https://github.com/user-attachments/assets/99383adc-0001-4bdc-939d-ea16833fe1ab)
*i love regex and i don't care who knows*

![image](https://github.com/user-attachments/assets/31128e65-c66b-452c-add7-93ce9b569ba7)

![image](https://github.com/user-attachments/assets/bd4bc8b3-9116-48c5-be38-83f8c392126b)

![image](https://github.com/user-attachments/assets/97dab233-2130-40c6-b8ab-b7f18cfdf327)

![image](https://github.com/user-attachments/assets/8272d6ed-4442-4997-be4e-1a0f11a7720a)

![image](https://github.com/user-attachments/assets/68974d49-12f4-495f-8f24-066bb0d76fb0)

![image](https://github.com/user-attachments/assets/44711263-a6b8-4529-99d4-ec35eee3c58d)

*although there were plenty more questions, they started to not be about kql and instead be entirely unrelated questions about finding the twitter handles of cybersecurity personalities. this seems like a lazy waste of time to me, which is disappointing as someone who was interested in learning kql. if this is the last thing you see on this page, it's because KC7 has disappointed me.*

