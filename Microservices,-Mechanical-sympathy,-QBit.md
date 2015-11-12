##Microservices
If you are interested in software, engineering, or just happen to be around people who are interested. I am sure that you have heard about the buzz around Microservices. Popular names such as Amazon and Netflix are using the Microsevices architectural and many more are considering to switch over to this powerful architectural. What are Microsevices? and why so many developers and software engineers are choosing to use Microsevices?

On a high level. The common way of building software is the monolithic way; meaning all parts/services of the software you are building is one huge process. If you want to add a capability to it you have to change the entire code/system because you are dealing with one huge block, all services/capabilities of the software is one process.
On the other hand with a Microservice architectural each service/capability has its own process. These services can talk to each other via REST or a simple messaging queue. With Microservices you can easily add a service/capability without changing your system because each service has its own process. Here is a representation to demonstrate:

![](http://1.bp.blogspot.com/-mOX1RqDr-Ig/Vjrn4i2ab2I/AAAAAAAAAWY/MVl68wlsjGY/s1600/Screen%2BShot%2B2015-11-04%2Bat%2B9.21.16%2BPM.png)

Also when you want to deploy your program, with monolith you have copy the entire system as one block and copy it to many servers. On the other hand with Microsevices when you want to deploy you have the option to copy the needed services to the servers as needed.

Lets look at Netflix.com for example. As mentioned before Netflix uses the Microservice approach. There are so many services running in the background in order to get the final product of Netflix that we all like. Some of these services are as follows: Service for processing payments, Service for recommending movies, Services for searching for movies, Service for renewing you membership, and many more.    

![](http://3.bp.blogspot.com/-cyCsTLEgfPE/Vjrn2yuQfjI/AAAAAAAAAWQ/lAPu4_dagY4/s1600/Screen%2BShot%2B2015-11-04%2Bat%2B9.21.45%2BPM.png)

All of these services can talk to each other via REST, Websocket, or a simple messaging queue. The communication between services in a Microservice architecture is stateless meaning that each request between services is independent, in other words lets say a service broke in your system the service next to it should not be affected. It should continue to run as usual. Also in a Microsevice architecture each service would be responsible for its own data. 

The Microsevice approach will make your system or application loosely coupled if for example you have thought of an idea for your application after you have finished your application. You can easily add a service that reflects your idea without changing your entire system. You can treat your system as if it was built by many small blocks (Microservices) if something breaks you can easily fix it or replace it. You can easily assign small groups of people to work on a service (Microservice) for example you can assign a small group to work on the 'Recommendation engine service' that we have mentioned above in the MovieFlix example that would be much easier and more productive than assigning a huge group to work on a huge system.

A key aspect of Microservices is 'mechanical sympathy'. What is mechanical sympathy?

##Mechanical sympathy 

Originally the racing driver Jackie Stewart came up with the word 'Mechanical sympathy'. What he meant by it is that a driver gets the best out of his car by simply having a great understanding of how his car works. He does not need to know how to rebuild the engine or the transmission etc... he just needs to know how it works, and work in harmony with his car. Take a look at the following picture of a Formula one steering wheel:

![](http://2.bp.blogspot.com/-qJ21460eIkk/VjxYUwwMROI/AAAAAAAAAWs/iAjsh8qDf1k/s1600/steering_wheel.jpg)

It looks scary compared to an ordinary steeling wheel huh, don't be intimidated by all the nobs you see; for example one of them is used to make the car go faster but at the same time it will wear the engine down and consume more fuel, another one is to adjust the front and rear brake balance. so all these nobs are just tools for the driver to get the most speed out of his car, this explains "mechanical sympathy". This is also explained this way by Martin Thompson.

We believe it is very similar in computer science, developers can write very fast code if they have a good understanding of how the hardware used in computing (CPU, L1 cache, L2, L3, main memory, etc...) works.

We also proved that to be the case. With our QBit Library we practice the Microservice architecture and mechanical sympathy, and we were able to get close to 200 million ping pong calls per second which is an incredible speed.

![QBit the microservice framework for java](https://docs.google.com/spreadsheets/d/1kd3gjyyz1MyTJvNLJ-BC0YIkzIU-8YYLLrxpjUl0TBQ/pubchart?oid=781959089&format=image)

In the following sections will introduce QBit, show how we are using Microservices and mechanical sympathy in order to get this incredible speed.  

##What is QBit?

QBit is a Java microservice lib. QBit is a reactive programming lib for building microservices - JSON, HTTP, WebSocket, and REST. QBit uses **reactive programming** to build elastic REST, and WebSockets based cloud friendly, web services. SOA evolved for mobile and cloud. **ServiceDiscovery**, **Health**, **reactive StatService**, **events**, **Java idiomatic** reactive programming for Microservices.

With QBit everything is a queue. You have a choice. You can embrace it and control it. You can optimize for it. Or you can hide behind abstractions. QBit opens you up to peeking into what is going on, and allows you to pull some levers without selling your soul.

QBit is a library not a framework. You can mix and match QBit with Spring, Guice, etc.

####Metrics, Monitoring, Health checks

With Microservices; Metrics, Health checks, and monitoring are not only present to be able to graph them and understand them over time but you should be able to query these metrics and make decision based on them. A true Mircoservice embraces the ability not just to monitor but also to react. This is what we do with QBit. We will go over a simple 'Hello World' example to demonstrate how to query or to access the service, to see the health status of the service, to list all healthy nodes (Node is service, service bundle, queue, or server endpoint that is being monitored), to list all healthy nodes, and to show service stats and metrics.

You can get the code for all the examples you find on this tutorial from here:

```bash
git clone https://github.com/MammatusTech/QBit-Microservices-Course.git
```

####build.gradle Listing for the hello-world example

```java
/*
 * Copyright (c) 2015. Rick Hightower, Mammatus Technology (http://www.mammatustech.com/)
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *  		http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 * QBit - The Microservice lib for Java : JSON, WebSocket, REST. Be The Web!
 */
group 'qbit-ex'
version '1.0-SNAPSHOT'

apply plugin: 'java'

apply plugin: 'application'


mainClassName = "com.mammatustech.HelloWorldService"


compileJava {
    sourceCompatibility = 1.8
}

repositories {
    mavenCentral()
    mavenLocal()
}

dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.11'
    compile group: 'io.advantageous.qbit', name: 'qbit-admin', version: '0.9.1.RELEASE'
    compile group: 'io.advantageous.qbit', name: 'qbit-vertx', version: '0.9.1.RELEASE'

}
```

####HelloWorldService.java Listing

```java
package com.mammatustech;


import io.advantageous.qbit.admin.ManagedServiceBuilder;
import io.advantageous.qbit.annotation.RequestMapping;


@RequestMapping("/hello")
public class HelloWorldService {


    @RequestMapping("/hello")
    public String hello() {
        return "hello " + System.currentTimeMillis();
    }

    public static void main(final String... args) {
        final ManagedServiceBuilder managedServiceBuilder =
                ManagedServiceBuilder.managedServiceBuilder().setRootURI("/root");

        /* Start the service. */
        managedServiceBuilder.addEndpointService(new HelloWorldService())
                .getEndpointServerBuilder()
                .build().startServer();

        /* Start the admin builder which exposes health end-points and meta data. */
        managedServiceBuilder.getAdminBuilder().build().startServer();

        System.out.println("Servers started");


    }


}
```

####Run the service

```bash
cd ~/hello-world
gradle run

Servers started
> Building 75% > :hello-world:run
``` 

####Hit the service with a query

```bash
curl http://localhost:8080/root/hello/hello
"hello 1447136327482"
```

####Check the health for this service

```bash 
curl http://localhost:8080/__health
"ok"
```
Returns "ok" if all registered health systems are healthy.

####List all running services

```bash
curl http://localhost:7777/__admin/all-nodes/
["HelloWorldService"]
```

####List all healthy nodes

```bash
http://localhost:7777/__admin/healthy-nodes/
["HelloWorldService"]
```

####Show service's stats and metrics

```bash
curl http://localhost:8080/__stats/instance
{"MetricsKV":{"application.title.goes.here.engin3.local.jvm.thread.daemon.count.min":10,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.median":11,"application.title.goes.here.engin3.local.jvm.up.time.seconds.median":240,"application.title.goes.here.engin3.local.jvm.thread.peak.count.max":35,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.mean":1.957786E7,"application.title.goes.here.engin3.local.jvm.up.time.minutes.min":1,"application.title.goes.here.engin3.local.jvm.up.time.minutes.count":7,"application.title.goes.here.engin3.local.jvm.mem.heap.used.count":8,"application.title.goes.here.engin3.local.jvm.mem.heap.used.max":79327816,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.median":19749160,"application.title.goes.here.engin3.local.jvm.up.time.minutes.max":7,"application.title.goes.here.engin3.local.jvm.up.time.seconds.std":120.0,"application.title.goes.here.engin3.local.jvm.mem.heap.free.median":200241676,"application.title.goes.here.engin3.local.jvm.thread.started.count.median":36,"application.title.goes.here.engin3.local.jvm.mem.heap.max":3817865216,"application.title.goes.here.engin3.local.jvm.os.load.level.mean":3.8,"application.title.goes.here.engin3.local.jvm.mem.heap.free.mean":2.01478624E8,"application.title.goes.here.engin3.local.jvm.up.time.minutes":7,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.max":20615648,"application.title.goes.here.engin3.local.jvm.thread.count.min":32,"application.title.goes.here.engin3.local.jvm.thread.count.median":34,"application.title.goes.here.engin3.local.jvm.thread.started.count.mean":35.666668,"application.title.goes.here.engin3.local.jvm.up.time.seconds.count":7,"application.title.goes.here.engin3.local.jvm.mem.total":257425408,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.count":8,"application.title.goes.here.engin3.local.jvm.thread.peak.count.median":34,"application.title.goes.here.engin3.local.jvm.os.load.level.std":1.1661904,"application.title.goes.here.engin3.local.jvm.thread.started.count.max":37,"application.title.goes.here.engin3.local.jvm.mem.heap.free.min":178097592,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.min":17808176,"application.title.goes.here.engin3.local.jvm.mem.heap.free.count":8,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.max":11,"application.title.goes.here.engin3.local.jvm.thread.started.count.count":3,"application.title.goes.here.engin3.local.jvm.up.time.minutes.mean":4.0,"application.title.goes.here.engin3.local.jvm.thread.count.max":35,"application.title.goes.here.engin3.local.jvm.os.load.level.median":4,"application.title.goes.here.engin3.local.jvm.thread.started.count":37,"application.title.goes.here.engin3.local.jvm.mem.heap.free.max":234862872,"application.title.goes.here.engin3.local.jvm.thread.peak.count":35,"application.title.goes.here.engin3.local.jvm.up.time.seconds.mean":240.0,"application.title.goes.here.engin3.local.jvm.thread.peak.count.std":1.2472191,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used":20493488,"application.title.goes.here.engin3.local.jvm.thread.count.count":3,"HelloWorldService":1,"application.title.goes.here.engin3.local.jvm.up.time.seconds":420,"application.title.goes.here.engin3.local.jvm.up.time.seconds.min":60,"application.title.goes.here.engin3.local.jvm.thread.count":35,"application.title.goes.here.engin3.local.jvm.up.time.minutes.std":2.0,"application.title.goes.here.engin3.local.jvm.up.time.minutes.median":4,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.mean":10.5,"application.title.goes.here.engin3.local.jvm.mem.heap.used":79327816,"application.title.goes.here.engin3.local.jvm.thread.started.count.min":34,"application.title.goes.here.engin3.local.jvm.os.load.level.min":2,"application.title.goes.here.engin3.local.jvm.up.time.seconds.max":420,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.std":1012397.7,"application.title.goes.here.engin3.local.jvm.mem.heap.used.mean":5.5946792E7,"application.title.goes.here.engin3.local.jvm.mem.heap.used.std":1.6734474E7,"application.title.goes.here.engin3.local.jvm.os.load.level":5,"application.title.goes.here.engin3.local.jvm.mem.non.heap.max":-1,"application.title.goes.here.engin3.local.jvm.thread.started.count.std":1.2472191,"application.title.goes.here.engin3.local.jvm.thread.peak.count.count":3,"application.title.goes.here.engin3.local.jvm.os.load.level.max":5,"application.title.goes.here.engin3.local.jvm.thread.daemon.count":11,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.count":2,"application.title.goes.here.engin3.local.jvm.mem.heap.used.min":22562536,"application.title.goes.here.engin3.local.jvm.thread.peak.count.min":32,"application.title.goes.here.engin3.local.jvm.os.load.level.count":5,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.std":0.5,"application.title.goes.here.engin3.local.jvm.thread.peak.count.mean":33.666668,"application.title.goes.here.engin3.local.jvm.thread.count.std":1.2472191,"application.title.goes.here.engin3.local.jvm.mem.heap.free.std":1.6734474E7,"application.title.goes.here.engin3.local.jvm.thread.count.mean":33.666668,"application.title.goes.here.engin3.local.jvm.mem.heap.used.median":57183732,"application.title.goes.here.engin3.local.jvm.mem.heap.free":178097592},"MetricsMS":{"application.title.goes.here.engin3.local.jvm.gc.collector.ps.scavengecollection.time":[11]},"MetricsC":{"HelloWorldService.startBatchCount":1,"application.title.goes.here.engin3.local.jvm.gc.collector.ps.scavengecollection.count":1,"HelloWorldService.receiveCount":1},"version":1}
```

As you can see with QBit monitoring, health check, and metrics are very easy to retrieve. You can just query them, that enables you to easily react.

##QBit Reactor

In order to scale with a microservice architecture you need asynchronous calls put in place because with a microservice architecture you have components/services connected to each other via REST across different servers and processes. This introduces all sorts of coordination issues because now you have to consider issues like Network latency, fault tolerance, etc... And coordinating asynchronous calls is somewhat difficult. But in order to have a true microservice architecture you need to deal with asynchronous calls. As Martin Fowler mentioned in one of his papers

> "Any time you have a number of synchronous calls between services you will encounter the multiplicative effect of downtime. Simply, this is when the downtime of your system becomes the product of the downtimes of the individual components. You face a choice, making your calls asynchronous or managing the downtime."
([Microservices paper by Martin Fowler](http://martinfowler.com/articles/microservices.html)).

QBit provides support for coordinating asynchronous calls and avoiding cascading failures. 

To conclude if you see a tutorial that makes a lot of synchronous calls and does not discuss eliminating cascading failures and the need for asynchronous programming, realize you are not really reading a microserivce tutorial, you are reading a tutorial most likely on how to expose your classes as REST. Microservices is more. This is a microservices tutorial.

Asynchronous programming is also very important if you want to make the best use of your hardware. There is little point in starting up thousands of threads that are waiting on IO. Instead you can have fewer CPU threads and use a async model.

An asynchronous programming model is not in and of itself a reactive programming model. You need asynchronous model before you can have a truly reactive model. In order to have a reactive model, you need to be able to coordinate asynchronous calls.
 