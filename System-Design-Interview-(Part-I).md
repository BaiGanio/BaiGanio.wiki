[[Home|Home]]
<a id="top"></a>
<details>
  <summary><strong>📘 CHAPTER I: From Zero To Millions Of Users</strong></summary>

---

As the journey of a thousand miles starts with a single step, our journey to millions of users begins with a few core steps. Each step introduces a new challenge, and scaling systems follows the same pattern.
#### Step 1: Each first step is always the same  

 Pack all of your stuffs in one bag and you are ready to go. For our journey, this means that we can start with all in one approach like       Single Server Setup, where we can handle in one place our web app, database, cache, etc. 

#### Step 2:  Layers 

For targeting millions of users, Single Server Setup is not enough. Often the journey requires each resource used to be in its own tier/layer, thus why it can scale independently. For us, this mean to separate the web server from the database, which will allow both to be maintained by their own demands. For simplicity, we’ll call them Web Tier and Database Tier. 

#### Step 3:  Vertical scaling 

With the growth of our users, from time to time we’ve seen increased traffic to our website and our web server is reaching its load limit. Here we should face a new approach called Vertical Scaling, which means to scale-up, which in simple terms means just adding more RAM and CPU to the server, so it can handle this increased demand. But we are targeting to millions of users, so when the user base continuous to grow, adding more RAM and CPU to a server have its own physical limitations. Besides, we’ve seen that when the server is down, none of our users can reach the website. 

#### Step 4: Horizontal scaling  

This failover issue can be addressed with the horizontal scaling approach. In this case, it means to scale-out - add one or more servers to our pool of resources if needed. As guest, we can remove one/many once don’t needed. 

#### Step 5: Wrap up of the previous steps 

It’s time to address what we’ve learned so far and put to action the knowledge gathered. Let’s tackle our Web Tier and resolve the failover issue we are facing. The easiest way is to add one more server and a load balancer. The idea here is that the Load Balancer could collect all incoming request from the internet and then, via private IPs, to route the request to a specific server. This way, if one server is down, the other can handle the demand until a new server is configured. But, while resolving this issue, a new one occurs on the Database tier. Database starts to face increasing load of read/write operations. It’s a single database, so we can tackle this issue as well. The one of the common approaches is so called DB replication. In simple terms, this means that we should have one master database, which will take all write (insert/update/delete) operations, and a slave database, which will handle only read operations. This model allows more queries to be processed in parallel. The failover of the master database is resolved by promoting the slave database to master and it will handle all read/write operations until the new slave database is available. 

#### Step 6: Polish the load/response time with Cache tier and CDN 

Often, to be able to offload a database, we can use cache to store frequently requested data, which later will be served more quickly. The cache is a temporary data store layer which boost the application performance by reducing the calls to the database. While it’s quite useful, several pitfalls must be taken in consideration: expiration of the cache – if it expires too soon, frequent calls to the database will be made. If expiration is too long, then data will be outdated. The cache and the data store are not in sync as the data modifying operations are not in a single transaction. Besides, a single cache server is guaranteed to be the single point of failure, so several might be required to be able to ensure that the system will work if one cache server is down. Other commonly used approach to increase response time is the use of CDN (content delivery network), which is geographically dispersed servers used to serve static content like videos, images, CSS and other. The common pitfalls are that they are run by 3rd party companies, where it’s paid for data transfer in and out of the CDN. Also, expiration of the cached item in the CDN is important, plus the availability when this 3rd party service goes down. 

#### Step 7: The State  

While we were polishing performance and resolving failovers, a new issue occurs, and it’s related to the horizontal scaling of the Web tier. While we were in the Single Server Setup scenario, we weren’t forced to think about the state of the user data, as we were keeping /remembering it from one request to another. This client data could be a choosy of preferred language or favorite color theme. Without knowing, we were using a stateful architecture for our Web tier. But now. With demand for more servers, this state couldn’t be persisted from server to server, so the requests of the same user should be routed to the one and the same server. While this is kind of convenient approach, a more robust solution can come in handy. We can use stateless architecture, where we have a separated data store (relational or NoSQL database) for the state and all servers can connect to it. This will allow the load balancer to route to any server now. Plus, we can add and remove as many servers as we need, which means we can autoscale our Web tier easily. 

#### Step 8: Data center 

We are quite there to millions of users, but now quite... yet. We can imagine, that in our setup, instead of scaling servers, we are scaling the data center.  As near a million users across Europe, the demand for better service is growing. Traffic needs to be routed to a region where demand is higher. Thus, why we can have one data center (DC) in East Europe and one in West Europe. This will guarantee better load/response time based on the closest location of the user to a DC. The last one requires the use of GeoDNS, which will allow the Load Balancer to route to the nearest DC. One of the common pitfalls might be the data synchronizations between the centers. Often, as the use of local/regional cache and shared data, when one DC is down, the data from it doesn’t persist in the one DC which is available. This is resolved by data replication across the DCs. 

#### Step 9: The messaging 

While trying to leverage on the scale of large application, one preferred method to support asynchronous request between the servers is the Message queue. It's a component which can be stored in memory and can be used to distribute this request. So, in case one server produces a message (thus why called producer\publisher), the last one is stored in the queue. In this scenario, we don't need to worry if the other server or services are available. In the other case, when the consumer service reads the message from the queue, it won't need to worry if the publisher is available or not. Like this we can scale both sides, the publisher and the consumer, independently.

#### Step 10: Logging, metrics and automation

Big applications require investment in such tools, as it is essential for the whole health of the system. Logging errors, for example, might require other tools to aggregate them and to provide a centralized view. Collecting metric data about CPU, memory, disk I/O, cache, daily active users are also one of the most essential. For automation, we can point to continuous integration (CI), where we can verify that each code check in is verified via build, test, deploy processes, which will increase the developer productivity.

#### Step 11: Database scaling

Now, when we serve millions of users daily, we are about to face another problem - millions of users means a tons of data produced.
We had to handle this next. We already know that we can use vertical scaling to fulfill the demand. More RAM, more CPU, more disk. One of the modern top tier servers provides 24 TB of RAM and can hadle and store a bunch of data. But the drawback here are the physical limitations, the high cost and that only one server means absolutely single point of failure for the whole system. The more convenient approach is the horizontal scaling, where we can add more database servers. This will force us to shard our database. Each shard then will use the same schema, but the data will be strictly unique to the shard itself. To find the correct shard to access data is by using a hash function, the result of which will point to the appropriate shard. And again, the main component of this function will be the sharding key. Choosing the correct key will allow to route database queries to the correct database. For example, we need to sharding our users database. We can use the user_id as sharding key, and our has function would look like this: result = user_id % 4, where result for user with id = 4 is 0, then goes to shard 0 and for user with id = 5, the result will be 1, which will route to shard 1. Common issues here came when a single shard can no longer hold the data and the last one needs to be re-sharded and the sharding key to be updated. Also, the celebrity problem should be taken in consideration - it means that if you store data for Justin Bieber and Katy Perry in one shard. This will guarantee a lot of read operations. So, either each celebrity should have each own shard or further partitioning might be required. There is a problem when the data is shared across the servers. We cannot perform join operations, so we need to denormalize the data onto a single server, where we can query all our read requests and use caching as well to offload the database.

#### Final notes
As we saw so far, those simple 11 steps could bring us to the mountain of a million of users and more. But this is not the end of the journey. Those are just the first steps, not the whole journey. For a growing user base, constantly fine-tuning of the system is crucial. It's a repetitive exercise which never ends, and there is no single recipe for success. But knowing how to get there, will help you to stay there for a bit longer. 

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>


<details>
  <summary><strong>📘 CHAPTER II: Back Of The Envelope Estimation</strong></summary>

---
Back-of-the-envelope often stand for a quick thougth experiment used in system design interviews to check if given design can met the requirements. It's main goal it's not to be 100% accurate estimation, but rather to give a performance overview of the specified design.

* Power of two

Most data units are using a power of two. For example, an ASCII character is a sequence of 8 bits, which is one byte, which is 2^3. Small text files might be of size 1 KB which is 1024 B which is 2^10.  1MB high resolution photo is about 1 048 000 B which is 2^20. Massive data centers like Google and Amazon have petabytes, which is 2^50. This might help us to estimate the data volume  and the storage more quickly.

* Latency in computer operations

This knowledge will help us to build intuition for a system bottlenecks. While choosing for Memory vs. Disk always prefer RAM as it is about 200 000 times faster than the modern SSDs. For example, reading 1MB from the RAM might take about 250 microseconds, while reading 1MB from disk might take 30 milliseconds. Also, sending a packet from the USA to Europe might take 150 milliseconds, while roundtrip in the same datacenter takes only 50 microseconds.
* Availability number

This is the ability of the system to stay operational over time. This is measured in percentage and most providers like Google, Amazon provide uptime near 99.9%. This means downtime about 3–4 days for the whole year. Other of their services provide better availability, like 99.999%, which is equal to 5–6 minutes downtime for the whole year.
* Twitter QPS and storage

Let's assume that Twitter have 300 million users and half of them are daily active. Each active user posts 2 tweets daily on average, and 10% of those contains media. The data should be stored for 5 years. Basically, the estimation goes like this:
150 million * 2 tweets / 24 hours / 3600 second = around 3500 tweet queries per second (QPS). The peak usually is estimated by multiplying by 2, so in the peak moments we should have QPS * 2 =  around 7000 tweets per second. On the other side, if we assume that one media file is 1MB large, then media storage =  150 million * 2 tweets * 10% media * 1MB =  around 30 TB per day. For about of 5 years it is like 30 TB * 365 days * 5 years = around 55 PB of storage. 
* Final notes

Back-of-the-envelope estimation is a process which aims problem-solving than results. It is an experiment which tests which design will meet the requirements.

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>📘 CHAPTER III: Framework For System Design Interviews</strong></summary>

---

System design interviews have the purpose to simulate real-case collaboration. The goal is to be shown the way of thinking on the problem, clarifying some of the requirements, defending decisions responding on feedback and asking questions all the time.

* #### Step 1: Understand the problem and establish a scope

Here the main goal is to start asking questions and gather information. Each assumption should be written down. Here is the point that everything that shapes the system should be clarified - features, user scale (0-1Million), traffic etc.

* #### Step 2 : Propose high level design

Initial blueprint should be shared where key components should be sketched and some of the most common use cases should be discussed. Also, back-of-the-envelope estimation should be included, which will proof that the design will met the requirements.

* #### Step 3: Design deep dive

Once the scope and the design are aligned, it's time to explore some components in details. There is no single focus component. It depends on the seniority. Like for URL shortener a hash strategy might be a key topic, but like for chat - latency and presence might matter more.

* #### Step 4: Wrap up

Closing with concise recap and addressing potential future bottlenecks, failure scenarios, how the system evolves from zero to million.

* #### Final notes

Key for the hole is to ask questions, collaborate actively with the interviewer like teammate and avoid rushing into solutions. Stay calm, curious and keep pushing forward.

<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>📘 CHAPTER IV: Design A Rate Limiter - (LATEST)</strong></summary>

---

Often in a system with a lot of users, the volume of request sent back to that system is increasing also. So, here we face a small issue. How to limit the user requests over specific time period, so the overall load to be decreased. For example, we can restrict the user to create no more than 2 posts per second or only 10 accounts to be created from the same IP per day. There is a lot of benefits designing a rate limiter besides offloading the server. Also, it helps to reduce cost if third party APIs are used. And the most beneficial is that it prevents Denial of Service (DoS) attacks, by simply blocking the excess calls. 

* ### Step 1 – Understand the problem and establish design scope

On this step is quite right to ask questions like what kind of limiter will be build – client-side or server-side. Should it limit on user Id, IP or other data. Should it be a separate service or should be implemented in existing application code. Should the system inform back the blocked user. 

NOTE: Additional requirements could be pointed by the person leading the interview. Take them in consideration.

* ### Step 2. Propose high-level design

But here comes the catch. This choice is suitable and even better if there is used microservice architecture and this API gateway is already included. But in most cases other properties matter as well. Like what is the technology stack used, the programming language. Will be implemented ourselves or be used as third party. And the most important is to be defined the algorithm which suits the requirements.
Algorithms:
- Token Bucket – we start with full bucket of pre-defined size of tokens(requests), let’s say 4. Also, we put/refill on preset time rate 2 tokens per second. If the bucket is full - we add nothing. Each request consumes 1 token. If the bucket is empty – the request is dropped. Note: if we limit on IP – we should have bucket for each IP. If we limit on API endpoints – we should have bucket for each endpoint.
- Leaking Bucket – this algorithm is implemented as (FIFO) first-in-first-out queue. When request is sent – the queue is checked. If is full – the request is dropped, else it’s added to the queue. On regular intervals the requests are taken from the queue.
- Fixed Window Counter Algorithm – this algorithm work with pre-defined time windows, let’s say 1 second and fixed-size of allowed requests, let’s say 5. There is a counter for each window which increments by each request. If the counter gets equal to the allowed threshold – the following requests are dropped. One problem here is that with this approach, at the edges of each window there could be valuated more request than the allowed quota.



<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>CHAPTER V: Design Consistent Hashing</strong></summary>

---

#### 📘 END CHAPTER V 
<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>CHAPTER VI:</strong></summary>

---

#### 📘 END CHAPTER VI 
<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

<details>
  <summary><strong>CHAPTER VI:</strong></summary>

---

#### 📘 END CHAPTER VII 
<strong>[⬆️ Back to Top](#top)</strong>

---

</details>

