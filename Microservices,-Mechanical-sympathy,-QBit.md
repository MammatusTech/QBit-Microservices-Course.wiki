##Microservices
If you are interested in software, engineering, or just happen to be around people who are interested. I am sure that you have heard about the buzz around Microservices. Popular names such as Amazon and Netflix are using the Microsevices architectural and many more are considering to switch over to this powerful architectural. What are Microsevices? And why so many developers and software engineers are choosing to use Microsevices?

On a high level, the common way of building software is the monolithic way; meaning all parts/services of the software you are building is one huge process. If you want to add a capability to it you have to change the entire code/system because you are dealing with one huge block, all services/capabilities of the software is one process.

On the other hand with a Microservice architectural each service/capability has its own process. These services can talk to each other via REST or a simple messaging queue or other wire protocols. With Microservices you can easily add a service/capability without changing your system because each service has its own process. Here is a representation to demonstrate:

![](http://1.bp.blogspot.com/-mOX1RqDr-Ig/Vjrn4i2ab2I/AAAAAAAAAWY/MVl68wlsjGY/s1600/Screen%2BShot%2B2015-11-04%2Bat%2B9.21.16%2BPM.png)
[edit](https://docs.google.com/document/d/1xdj_O19POv1xOSig8dosGKOC3TRu5B7yTM0sq04TaOQ/edit) - [display](http://1.bp.blogspot.com/-mOX1RqDr-Ig/Vjrn4i2ab2I/AAAAAAAAAWY/MVl68wlsjGY/s1600/Screen%2BShot%2B2015-11-04%2Bat%2B9.21.16%2BPM.png)

There are advantages of the monolithic approach, but the monolithic approach has problems scaling. And it becomes harder to release changes in the monolithic approach.

Also when you want to deploy your program, with monolith you have to copy the entire system as one block and copy it to many servers. On the other hand with Microsevices when you want to deploy you have the option to copy the needed services to the servers as needed.

Lets look at Amazon.com for example. As mentioned before Amazon uses the Microservice approach. There are so many services running in the background in order to get the final product of Amazon that we all like. Some of these services are as follows: Service for processing payments, Service for recommending movies, Service for searching for movies, Service for renewing you membership, and many more.    

![](http://3.bp.blogspot.com/-rG63lK2hyMM/Vkl_nVpHPWI/AAAAAAAAAXA/z3rCZuKasTY/s1600/Screen%2BShot%2B2015-11-15%2Bat%2B11.01.54%2BPM.png)
[edit](https://docs.google.com/document/d/1xdj_O19POv1xOSig8dosGKOC3TRu5B7yTM0sq04TaOQ/edit) - [display](http://3.bp.blogspot.com/-rG63lK2hyMM/Vkl_nVpHPWI/AAAAAAAAAXA/z3rCZuKasTY/s1600/Screen%2BShot%2B2015-11-15%2Bat%2B11.01.54%2BPM.png)

All of these services can talk to each other via REST, Websocket, or a simple messaging queue. The communication between services in a Microservice architecture is stateless meaning that each request between services is independent, in other words lets say a service broke in your system the service next to it should not be affected. It should continue to run as usual. Also in a *Microsevices Architecture* each service would be responsible for its own data. 

The Microsevices approach will make your system or application loosely coupled. If for example you have thought of an idea for your application after you have finished your application, you can easily add a service that reflects your idea without changing your entire system. You can treat your system as if it was built by many small blocks (Microservices) if something breaks you can easily fix it or replace it. You can easily assign small groups of people to work on a service (Microservice) for example you can assign a small group to work on the 'Recommendation engine service' that we have mentioned above in the Amazon example that would be much easier and more productive than assigning a huge group to work on a huge system.

Using Microservices is not [free lunch](http://highscalability.com/blog/2014/4/8/microservices-not-a-free-lunch.html). The advantages come with some things that must be overcome. A Microservice architecture is inherently distributed. Distributed applications are harder to debug. This is why health systems and monitoring is so important with Microservices. Also, when working with a highly distributed application, you have to worry about cascading failures. The Microservices must be able to handle downstream failures and remain responsive. 

A key aspect of Microservices is 'mechanical sympathy'. **What is mechanical sympathy?**
NOT SURE IF THIS IS TRUE PER SE. (RICK)
YOU MIGHT NEED ANOTHER LEAD INTO THIS.

##Mechanical sympathy 

Originally the racing driver Jackie Stewart came up with the word 'Mechanical sympathy'. What he meant by it is that a racing car driver gets the best out of his car by simply having a great understanding of how his car works. He does not need to know how to rebuild the engine or the transmission etc. He just needs to know how it works, and work in harmony with his car, and he needs to know the mechanical characteristics of the car he is driving. Take a look at the following picture of a Formula one steering wheel:

![](http://2.bp.blogspot.com/-qJ21460eIkk/VjxYUwwMROI/AAAAAAAAAWs/iAjsh8qDf1k/s1600/steering_wheel.jpg)

It looks scary compared to an ordinary steeling wheel. Don't be intimidated by all the nobs you see; for example one of them is used to make the car go faster but at the same time it will wear the engine down and consume more fuel, another one is to adjust the front and rear brake balance. So all these nobs are just tools for the driver to get the most speed out of his car, this explains "mechanical sympathy". This is also explained this way by Martin Thompson.

IS THIS A QUOTE? SHOULD WE USE A BLOCK QUOTE HERE? (RICK)
IT IS NOT a QUOTE, he just used a similar example to explain (Fadi)

We believe it is very similar in computer science, developers can write very fast code if they have a good understanding of how the hardware used in computing (CPU, L1 cache, L2, L3, main memory, etc...) works.

We also proved that to be the case. With our QBit Library we are inspired by *Microservices Architecture* and *mechanical sympathy*, and we were able to get close to 200 million ping pong calls per second which is an incredible speed.

![QBit the microservice framework for java](https://docs.google.com/spreadsheets/d/1kd3gjyyz1MyTJvNLJ-BC0YIkzIU-8YYLLrxpjUl0TBQ/pubchart?oid=781959089&format=image)

In the following sections will introduce QBit, show a few aspects of how we are using lessons from Microservices and mechanical sympathy in order to get this incredible speed, and provide an async, health conscious, monitored Microservices platform.  

##What is QBit?

QBit is a *service-oriented*, *reactive*, *micro-service* library. QBit revolves around having a *Java idiomatic service architecture*. Your services are Java classes. These services are guaranteed to only be called by one thread at a time. Since there are strong guarantees for thread safety your services can maintain state or be stateless. Since your services can maintain state then they can do things like keeping internal cache where the internal cache might just be a tree map or a hash map or your own data structure. Stateful services can also do things like reports statistics since they can easily have counters.

If you have a *CPU intensive service* that needs to maintain state, QBit allows you too *shard services in the same JVM*. There are built-in shard rules to shard based on method call arguments and you can create your own shard rules easily.

Data safety can be accomplished through using tools like *Cassandra*, *Kafka* or by *simply having services that replicate to another service peer*.  You can set the service up so it does not mutate its internal state, until a call to Kafka, or an update to Cassandra or call to a replica succeeds. The calls to the replica or async store or transactional message bus will be asynchronous calls.

In order to replicate to peers or find alternate downstream services in cases of failure, you must have *Service Discovery*, and QBit has this. QBit is easy to integrate with etcd, SkyDNS, and Consul or simply pushing or pulling JSON config files with Chef, Puppet or Consul Templates. It supports Consul, DNS and pushing/pulling JSON topology files out of the box. 

QBit enables the development of in-memory services, IO bound services, or both running in the same JVM, etc. QBit provides a cluster event bus (using idiomatic Java, i.e., interfaces, classes), a fast micro-batched queuing system based on streams of calls, shared services, round-robin services, as well as exposing services via REST/JSON or WebSocket (pluggable remoting) not to mention a `ServiceDiscovery` mechanism so services can find peers for replication. 

QBit services can automatically be enrolled in the QBit health system or the QBit stats system. QBit provides a `HealthService`, `ServiceDiscovery`, `EventService` and a `StatService`. The `StatService` can be integrated with `StatsD` to publish passive stats (QBit comes with StatsD integration as well as a pluggable Stats replicators). Or you can query the stats engine and react to the stats (counts, timings and levels). The `StatsService` is a reactive stats system that can be clustered. The `StatService` is reactive in that your services can publish to it and query it and react based on the results. You can implement things like rate limiting and react to an increased rate of something.  The `ServiceDiscovery` system integrates with the `HealthSystem` and Consul to roll up each of your internal services that make up you micro service and publish the composite availably of your micro service to a single HTTP endpoint or a dead mans switch in Consul (TTL). In short without going into a ton of detail, QBit fully embraces Microservices. Down to even publishing the REST interfaces as swagger meta-data to enable *API-gateways*. 

Whether QBIt is calling another async service or calling another QBit async service (remote or local) or is using a pool of services to call a blocking IO service one thing is clear, you need *async call coordination*.


##Metrics, Monitoring, Health checks

With a **microservice architecture**, *metrics*, *health checks*, and *monitoring* should not only be present to be able to graph and understand them over time, but you should be able to query these metrics and make decision based on them. This is a form of fast-lane data analytics. A true *mircoservices architecture* embraces the ability not just to monitor but also to react. In a **microservice architecture** services have to be reactive, self reporting, and report their health. Your Microservice has to work with the compute resources (EC2, your cloud orchestration, Mesosphere, docker, Heroku, etc.)  and they have to notify the compute resource orchestration for example when they are not healthy or for example if your system has to load users from a back-end system you should know how many users per second you have to load, if your system has to add new users you should know how many new users are being added. This is what we do with QBit. With QBit every service you create gets wired into the health system, gets wired into the stats system, and can monitor the method calls we are going to call (timing and counts). We will go over a simple 'Hello World' example to demonstrate how to query or to access the service, to see the health status of the service, to list all healthy nodes (Node is service, service bundle, queue, or server endpoint that is being monitored), to list all healthy nodes, and to show service stats and metrics.

You can get the code for all the examples you find on this tutorial from here:

```bash
git clone https://github.com/MammatusTech/QBit-Microservices-Course.git
```

####build.gradle Listing for the hello-world example

```java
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
gradle runHelloWorldService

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
By default when you use the `ManagedServiceBuilder` you get a health check on the same port as your main web service port.
The health check is not a simple endpoint that returns "ok" with a status 200. It in fact, it will check to see if all `ServiceQueue` services (internal and exposed) are still running. If a `ServiceQueue` or `ServiceServerEndpoint` does not check-in with the health system the health end point will return a 500 code with the message "fail". 

####Check health over admin
```bash
curl http://localhost:7777/__admin/ok
"true"
```

The above returns "true" if all registered health systems nodes are healthy.

####List all running services

```bash
curl http://localhost:7777/__admin/all-nodes/
["HelloWorldService"]
```

`HelloWorldService` is the only running service here.

####List all healthy nodes

```bash
http://localhost:7777/__admin/healthy-nodes/
["HelloWorldService"]
```

QBit's health system integrates with the QBit `ServiceDiscovery` service so if a service becomes unhealthy it can be unregistered in the `ServiceDiscovery` system. This works with the QBit [Consul](https://consul.io/) integration.

EDIT SUGGESTION USE jq to format the json. Also We should give the service a title so it does not use the default of "application.title.goes.here". Also we don't need to show all of the metrics. 

####Show service's stats and metrics

```bash
curl http://localhost:8080/__stats/instance
{"MetricsKV":{"application.title.goes.here.engin3.local.jvm.thread.daemon.count.min":10,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.median":11,"application.title.goes.here.engin3.local.jvm.up.time.seconds.median":240,"application.title.goes.here.engin3.local.jvm.thread.peak.count.max":35,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.mean":1.957786E7,"application.title.goes.here.engin3.local.jvm.up.time.minutes.min":1,"application.title.goes.here.engin3.local.jvm.up.time.minutes.count":7,"application.title.goes.here.engin3.local.jvm.mem.heap.used.count":8,"application.title.goes.here.engin3.local.jvm.mem.heap.used.max":79327816,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.median":19749160,"application.title.goes.here.engin3.local.jvm.up.time.minutes.max":7,"application.title.goes.here.engin3.local.jvm.up.time.seconds.std":120.0,"application.title.goes.here.engin3.local.jvm.mem.heap.free.median":200241676,"application.title.goes.here.engin3.local.jvm.thread.started.count.median":36,"application.title.goes.here.engin3.local.jvm.mem.heap.max":3817865216,"application.title.goes.here.engin3.local.jvm.os.load.level.mean":3.8,"application.title.goes.here.engin3.local.jvm.mem.heap.free.mean":2.01478624E8,"application.title.goes.here.engin3.local.jvm.up.time.minutes":7,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.max":20615648,"application.title.goes.here.engin3.local.jvm.thread.count.min":32,"application.title.goes.here.engin3.local.jvm.thread.count.median":34,"application.title.goes.here.engin3.local.jvm.thread.started.count.mean":35.666668,"application.title.goes.here.engin3.local.jvm.up.time.seconds.count":7,"application.title.goes.here.engin3.local.jvm.mem.total":257425408,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.count":8,"application.title.goes.here.engin3.local.jvm.thread.peak.count.median":34,"application.title.goes.here.engin3.local.jvm.os.load.level.std":1.1661904,"application.title.goes.here.engin3.local.jvm.thread.started.count.max":37,"application.title.goes.here.engin3.local.jvm.mem.heap.free.min":178097592,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.min":17808176,"application.title.goes.here.engin3.local.jvm.mem.heap.free.count":8,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.max":11,"application.title.goes.here.engin3.local.jvm.thread.started.count.count":3,"application.title.goes.here.engin3.local.jvm.up.time.minutes.mean":4.0,"application.title.goes.here.engin3.local.jvm.thread.count.max":35,"application.title.goes.here.engin3.local.jvm.os.load.level.median":4,"application.title.goes.here.engin3.local.jvm.thread.started.count":37,"application.title.goes.here.engin3.local.jvm.mem.heap.free.max":234862872,"application.title.goes.here.engin3.local.jvm.thread.peak.count":35,"application.title.goes.here.engin3.local.jvm.up.time.seconds.mean":240.0,"application.title.goes.here.engin3.local.jvm.thread.peak.count.std":1.2472191,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used":20493488,"application.title.goes.here.engin3.local.jvm.thread.count.count":3,"HelloWorldService":1,"application.title.goes.here.engin3.local.jvm.up.time.seconds":420,"application.title.goes.here.engin3.local.jvm.up.time.seconds.min":60,"application.title.goes.here.engin3.local.jvm.thread.count":35,"application.title.goes.here.engin3.local.jvm.up.time.minutes.std":2.0,"application.title.goes.here.engin3.local.jvm.up.time.minutes.median":4,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.mean":10.5,"application.title.goes.here.engin3.local.jvm.mem.heap.used":79327816,"application.title.goes.here.engin3.local.jvm.thread.started.count.min":34,"application.title.goes.here.engin3.local.jvm.os.load.level.min":2,"application.title.goes.here.engin3.local.jvm.up.time.seconds.max":420,"application.title.goes.here.engin3.local.jvm.mem.non.heap.used.std":1012397.7,"application.title.goes.here.engin3.local.jvm.mem.heap.used.mean":5.5946792E7,"application.title.goes.here.engin3.local.jvm.mem.heap.used.std":1.6734474E7,"application.title.goes.here.engin3.local.jvm.os.load.level":5,"application.title.goes.here.engin3.local.jvm.mem.non.heap.max":-1,"application.title.goes.here.engin3.local.jvm.thread.started.count.std":1.2472191,"application.title.goes.here.engin3.local.jvm.thread.peak.count.count":3,"application.title.goes.here.engin3.local.jvm.os.load.level.max":5,"application.title.goes.here.engin3.local.jvm.thread.daemon.count":11,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.count":2,"application.title.goes.here.engin3.local.jvm.mem.heap.used.min":22562536,"application.title.goes.here.engin3.local.jvm.thread.peak.count.min":32,"application.title.goes.here.engin3.local.jvm.os.load.level.count":5,"application.title.goes.here.engin3.local.jvm.thread.daemon.count.std":0.5,"application.title.goes.here.engin3.local.jvm.thread.peak.count.mean":33.666668,"application.title.goes.here.engin3.local.jvm.thread.count.std":1.2472191,"application.title.goes.here.engin3.local.jvm.mem.heap.free.std":1.6734474E7,"application.title.goes.here.engin3.local.jvm.thread.count.mean":33.666668,"application.title.goes.here.engin3.local.jvm.mem.heap.used.median":57183732,"application.title.goes.here.engin3.local.jvm.mem.heap.free":178097592},"MetricsMS":{"application.title.goes.here.engin3.local.jvm.gc.collector.ps.scavengecollection.time":[11]},"MetricsC":{"HelloWorldService.startBatchCount":1,"application.title.goes.here.engin3.local.jvm.gc.collector.ps.scavengecollection.count":1,"HelloWorldService.receiveCount":1},"version":1}
```

As you can see QBit supports monitoring, health checks, and metrics. You can just query them. That enables you to easily react to events such as a service or a downstream failure (happens often with a microservice architecture).

##QBit's Reactor

In order to scale with a *microservice architecture* you need asynchronous calls put in place because with a microservice architecture you have components/services connected to each other via REST across different servers and processes. This introduces all sorts of coordination issues because now you have to consider issues like network latency, fault tolerance, etc. Coordinating asynchronous calls is somewhat difficult. But in order to have a true *microservice architecture* you need to deal with asynchronous calls. As Martin Fowler mentioned in one of his papers

> "Any time you have a number of synchronous calls between services you will encounter the multiplicative effect of downtime. Simply, this is when the downtime of your system becomes the product of the downtimes of the individual components. You face a choice, making your calls asynchronous or managing the downtime."
([Microservices paper by Martin Fowler](http://martinfowler.com/articles/microservices.html)).



QBit provides support for coordinating asynchronous calls which is needed to support [reactive programming](https://github.com/MammatusTech/qbit-microservices-examples/wiki/Reactor-tutorial--%7C-reactively-handling-async-calls-with-QBit-Reactive-Microservices) which is need to avoiding cascading failures. If you are doing Microservice development, and you are not avoiding cascading failures than you are not really doing Microservice development. 

To conclude if you see a tutorial that makes a lot of synchronous calls and does not discuss eliminating cascading failures and the need for asynchronous programming, realize you are not really reading a Microserivces tutorial, you are reading a tutorial most likely on how to expose your classes as REST. Microservices is more. This is a Microservices tutorial.

Asynchronous programming is also very important if you want to make the best use of your hardware. There is little point in starting up thousands of threads that are waiting on IO. Instead you can have fewer CPU threads and use a async model.

An asynchronous programming model is not in and of itself a reactive programming model. You need asynchronous model before you can have a truly reactive model. In order to have a reactive model, you need to be able to coordinate asynchronous calls.

**What makes a system a reactive system?** The ability to handle a non-responsive system is what makes a reactive system reactive. The system has to be able to react to things like timeouts or downstream failures. The main mission of reactive system is to not have a cascading failure, and for the overall system to be resilient.

Things like async call coordination, handling async call timeouts, coordinating complex async calls, and populating caches based on events, and having periodic jobs to manage real-time stats, cache eviction, and complex call coordination is needed. A system that provides these things is a reactive system. In QBit the main interface to this reactive system is the **Reactor**.

The `Reactor` ensures that *async calls* come in on the same thread as the method calls and event publication that the `ServiceQueue` already handles not on a foreign thread so the callback handlers are thread safe. The `Reactor` is more or less a utility class to manage async calls and periodic jobs.

The `Reactor` works in concert with a `ServiceQueue` to manage async calls and schedule periodic jobs. Events and method calls that come through a `ServiceQueue` are guaranteed to come in on the same thread. The `ServiceQueue` based service is inherently thread safe. This is not a new idea *DCOM* supported this with active objects and apartment model threading, *Akka* supports this same concept with typed Actors and the LMAX architecture for trading uses the same principle (although souped up and highly optimized for high-speed trading). As it turns out, CPUs are fairly fast, and you can do a lot of operations per second on a single thread, quite a bit more than the IO hardware card can often handle. 

Thus if both events and method calls come in on the same thread, what happens when we call into another service or use a library that has a *callback or some sort of async future*. The *callback or async future* will come back on a foreign thread. We need a way to get that callback to come back on the same thread as the `ServiceQueue`. This is where the `Reactor` comes into play. The `Reactor` ensures that callbacks happen on the same thread as the `Service` running in a `ServiceQueue`.

If you adopt the QBit model, you embrace the fact that services can be stateful, even if the state is only counters and caches. You are in effect embracing in-memory services. This does not force you to manage state in a Java class, but it allows you to manage state and makes things like counters and stats collection child's play.

The missing link is *managing callbacks* so that they also come back on the same thread as the `ServiceQueue`. The `Reactor` allows callbacks to be handled like *events* and *method calls*. 


#### Reactor to manage async calls
```java

package io.advantageous.qbit.reactive;

…
public class Reactor {

   
    /** Add an object that is auto flushed.
     *
     * @param serviceObject as service object that will be auto-flushed.
     */
    public void addServiceToFlush(final Object serviceObject) {
       ….
    }

    /** Add a task that gets repeated.
     *
     * @param repeatEvery repeat Every time period
     * @param timeUnit unit for repeatEvery
     * @param task task to perform
     */
    public void addRepeatingTask(final long repeatEvery, final TimeUnit timeUnit, 
                                                     final Runnable task) {

       …
   }

   public CallbackBuilder callbackBuilder() {
        return CallbackBuilder.callbackBuilder(this);
    }

    public CoordinatorBuilder coordinatorBuilder() {
        return CoordinatorBuilder.coordinatorBuilder(this);
    }

…

   public process() {
       …
   }

}

```

You do not always need to create a callback via the Reactor. However, if you want to mutate the state of the `Service` based on a `ServiceQueue`, you will want to use a `Reactor`. Also the `Reactor` makes it convenient to have callbacks with timeouts. Those are the two use cases for the `Reactor`. You want to *enforce a timeout* or you want to *ensure that the callback executes on the same thread as the method calls and events so that the access to member variables of the service are thread safe*. The `Reactor` is stateful and meant to be owned by a single service actor (`ServiceQueue`). You must call the `Reactor`s `process` method periodically, and it is usually a good idea to do this in a `@QueueCallback` handler that handles `limit` (batch size limit has been met for our method/event queue), `idle` (our method/event queue is doing nothing), and `empty` (our queue method/event queue is empty). Calling the `Reactor`s process method gives the reactor a chance to drain callback handlers, and invoke any repeating jobs (as well as flush any collaborating service calls). (There is also a class called BaseService that handles the reactor correctly for you and provides some utility methods for tracking service stats, and more.)

####Reactor's example 

Will create a simple example to demonstrate how the reactor works. In this example will have the following components: 

* `HRService` (Human resources service) that is exposed via REST.
* `DepartmentRepo` which stores departments in a long term storage
Department a department object.
* `DepartmentRepoAsync` which is the async interface to `DepartmentRepo`.
* `Reactor` which coordinates calls to `DepartmentRepo`.
* `HRServiceMain` which constructs the servers and services queues (wiring).


Let’s look at `HRService`. `HRService` (Human Resource Service) is a s Service that is running on a `ServiceQueue` thread.

#### HRService 

```java

/** This is the public REST interface to the Human Resources services.
 *
 */
@RequestMapping("/hr")
public class HRService {

    private final Map<Integer, Department> departmentMap 
                               = new HashMap<>();

    private final Reactor reactor;
    private final DepartmentRepoAsync departmentRepoAsync;

    /**
     * Construct a new HR REST Service.
     * @param reactor reactor
     * @param departmentRepoAsync async interface to DepartmentStore
     */
    public HRService(final Reactor reactor, 
                                   final DepartmentRepoAsync departmentRepoAsync) {
        this.reactor = reactor;
        this.reactor.addServiceToFlush(departmentRepoAsync);
        this.departmentRepoAsync = departmentRepoAsync;
    }

    /**
     * Add a new department
     * @param callback callback
     * @param departmentId department id
     * @param department department
     */
    @RequestMapping(value = "/department/{departmentId}/", 
                                    method = RequestMethod.POST)
    public void addDepartment(final Callback<Boolean> callback, 
                              @PathVariable("departmentId") Integer departmentId,
                              final Department department) {

        final Callback<Boolean> repoCallback = reactor.callbackBuilder()
                .setCallback(Boolean.class, succeeded -> {
                    departmentMap.put(departmentId, department);
                    callback.accept(succeeded);
                }).build();

        //TODO improve this to handle timeout and error handling.
        departmentRepoAsync.addDepartment(repoCallback, department);

    }

    /** Register to be notified when the service queue is idle, empty, 
          or has hit its batch limit.
     */
    @QueueCallback({QueueCallbackType.EMPTY, 
               QueueCallbackType.IDLE, QueueCallbackType.LIMIT})
    private void process () {

        /** Call the reactor to process callbacks. */
        reactor.process();
    }

```

To use the `Reactor`, you must do the following:

- register collaborating services with `addServiceToFlush`.
- call the reactor’s `process` method from a `@QueueCallback method of the service that registers for idle, empty and limit notification`. 

The `Reactor`'s `process` method will handle registered coordinators, repeating jobs, collaborating service queue flushes, and callback timeouts & callbacks running on the same thread as the service queue. Now every time we make a call to our collaborating service we will use the callback builder from the reactor (`reactor.callbackBuilder`) so the reactor can manage the callback and if it times out. Let's break this down.

First we register the collaborating services with `addServiceToFlush`.

#### register collaborating services with addServiceToFlush
```java
public HRService(final Reactor reactor, 
                                final DepartmentRepoAsync departmentRepoAsync) {
       ...
        this.reactor.addServiceToFlush(departmentRepoAsync);
```

Next we call the reactor’s `process` method from a `@QueueCallback` method that registers for idle, empty and limit notification.

#### call the reactor’s process from a @QueueCallback method
```java

    /** Register to be notified when the service queue is 
      idle, empty, or has hit its batch limit.
     */
    @QueueCallback({QueueCallbackType.EMPTY, 
               QueueCallbackType.IDLE, QueueCallbackType.LIMIT})
    private void process () {

        /** Call the reactor to process callbacks. */
        reactor.process();
    }



```

TODO LEFT OFF HERE
This literally means if the queue is idle or empty or we reached the batch size limit, then run the reactor process method.  This works for most use cases, but you could opt to call reactor. Process after some other important event or after X number of calls to a certain method. The reactor `process` method is where it manages the service flushes, callbacks, periodic jobs, etc.

`DepartmentRepo` which stores departments in a long term storage for now is just a simple class to keep the discussion moving forward.

#### DepartmentRepo which stores departments

```java

package com.mammatustech.hr;

import java.util.HashMap;
import java.util.Map;

/**
 * Represents a storage repo. Imagine this is talking to MongoDB or
 * Cassandra. Perhaps it is also indexing the department name via
 * SOLR. It does all of this and then returns when it is finished.
 * If this in turn called other services, it would use a Callback instead of
 * returning a boolean.
 */
public class DepartmentRepo {

    private final Map<Long, Department> departmentMap = new HashMap<>();


    /**
     * Add a department.
     * @param department department we are adding.
     * @return true if successfully stored the department
     */
    public boolean addDepartment(final Department department) {

        departmentMap.put(department.getId(), department);
        return true;
    }
}

```
For now imagine it writing to database or *Cassandra* or *LevelDB* or something.

Since this is such a simple version, we don’t even need a Callback, but we do need one when we call it.

`DepartmentRepoAsync` which is the async interface to `DepartmentRepo` so it allows async access even though, it does not technically need it yet.

#### DepartmentRepoAsync which is the async interface to DepartmentRepo

```java
package com.mammatustech.hr;


import io.advantageous.qbit.reactive.Callback;

/**
 * Async interface to DepartmentRepo internal service.
 *
 */
public interface DepartmentRepoAsync {

    /**
     * Add a department to the repo.
     * @param callback callback which returns the success code async.
     * @param department department to add
     */
     void addDepartment(final Callback<Boolean> callback,
                        final Department department);

}

```

There is nothing special about the Department object.

#### Department Object
```java
package com.mammatustech.hr;

import java.util.ArrayList;
import java.util.List;

public class Department {

    private final long id;
    private final String name;
    private final List<Employee> employeeList;

    public Department(long id, String name, List<Employee> employeeList) {
        this.id = id;
        this.name = name;
        this.employeeList = employeeList;
    }

    public void addEmployee(Employee employee) {
        employeeList.add(employee);
    }

    public List<Employee> getEmployeeList() {
        return new ArrayList<>(employeeList);
    }

    public long getId() {
        return id;
    }
}

```

`HRServiceMain` constructs the servers and services queues and starts them up. It is the bootstrap class.


## HRServiceMain wires up DepartmentRepo and HRService
```java

/**
 * Default port for admin is 7777.
 * Default port for main endpoint is 8080.
 *
 * <pre>
 * <code>
 *
 *     Access the service:
 *
 *    $ curl http://localhost:8888/v1/...
 *
 *
 *     To see swagger file for this service:
 *
 *    $ curl http://localhost:7777/__admin/meta/
 *
 *     To see health for this service:
 *
 *    $ curl http://localhost:8888/__health
 *     Returns "ok" if all registered health systems are healthy.
 *
 *     OR if same port endpoint health is disabled then:
 *
 *    $ curl http://localhost:7777/__admin/ok
 *     Returns "true" if all registered health systems are healthy.
 *
 *
 *     A node is a service, service bundle, queue, or server endpoint that is being monitored.
 *
 *     List all service nodes or endpoints
 *
 *    $ curl http://localhost:7777/__admin/all-nodes/
 *
 *
 *      List healthy nodes by name:
 *
 *    $ curl http://localhost:7777/__admin/healthy-nodes/
 *
 *      List complete node information:
 *
 *    $ curl http://localhost:7777/__admin/load-nodes/
 *
 *
 *      Show service stats and metrics
 *
 *    $ curl http://localhost:8888/__stats/instance
 * </code>
 * </pre>
 */
public class HRServiceMain {

    public static void main(final String... args) throws Exception {

        /* Create the ManagedServiceBuilder which 
               manages a clean shutdown, health, stats, etc. */
        final ManagedServiceBuilder managedServiceBuilder =
                ManagedServiceBuilder.managedServiceBuilder()
                        .setRootURI("/v1") //Defaults to services
                        .setPort(8888); //Defaults to 8080 or environment variable PORT


        /* Build the reactor. */
        final Reactor reactor = ReactorBuilder.reactorBuilder()
                                .setDefaultTimeOut(1)
                                .setTimeUnit(TimeUnit.SECONDS)
                                .build();


        /* Build the service queue for DepartmentRepo. */
        final ServiceQueue departmentRepoServiceQueue = 
                            managedServiceBuilder
                                 .createServiceBuilderForServiceObject(
                                         new DepartmentRepo()).build();

        departmentRepoServiceQueue
                 .startServiceQueue()
                 .startCallBackHandler();
        
        /* Build the remote interface for department repo. */
        final DepartmentRepoAsync departmentRepoAsync =
                          departmentRepoServiceQueue
                              .createProxy(DepartmentRepoAsync.class);



        /* Start the service. */
        managedServiceBuilder.addEndpointService(
               new HRService(reactor, departmentRepoAsync)) //Register HRService
                .getEndpointServerBuilder()
                .build().startServer();

        /* Start the admin builder which exposes health 
                     end-points and swagger meta data. */
        managedServiceBuilder.getAdminBuilder().build().startServer();

        System.out.println("HR Server and Admin Server started");

    }
}

```

You can get the code for this example and all examples for this tutorial from:

```bash
git clone https://github.com/MammatusTech/QBit-Microservices-Course.git
```

####Run it
```bash
cd ~/reactor 
gradle runReactor 
```

##QBit idiomatic java

QBit embraces object oriented programming, it does this in a way that the objects can own their state and easily react to changes. This enables us to do in-memory computing. To demonstrate this will go over an event bus example.

QBit has an event bus. The event bus is loosely modeled after the Vertx event bus, except with QBit you can send strongly typed objects, JSON, Maps, etc. the event bus was written with the QBit library so it is not only a fast event bus, but it is an example of how to use QBit to write a fast service. An advantage of Using the event bus with QBit services is that the events come into the same queue that handles the method calls so that the events method calls are thread safe. Everything comes in on the same thread, events and methods. Also the event bus is a great way to include additional services without disrupting existing services. To demonstrate will go over the `employee example`. 


####The employee example

Let's build a set of services that can handle the hirring of a new employee. We want to add the employee to the payroll system, enroll the employee into the benefits system and we want to invite them to our community outreach program.
We will define four services but the first service will not know about the other service and so on. Then we can add more services in the future which can listen to events and participate in the new employee being hired.
This example uses two channels:  

####The channels 
```java
public static final String NEW_HIRE_CHANNEL = "com.mycompnay.employee.new";
public static final String PAYROLL_ADJUSTMENT_CHANNEL = "com.mycompnay.employee.payroll";
```

The first channel `NEW_HIRE_CHANNEL` is where we send new employee objects when they are hired. A whole slew of services could be listening to this channel.

An employee object looks like this:

####Employee object
```java
 public Employee(String firstName, int employeeId) {
            this.firstName = firstName;
            this.employeeId = employeeId;
        }

 public String getFirstName() {
            return firstName;
        }
        public int getEmployeeId() {
            return employeeId;
        }
        @Override
        public String toString() {
            return "Employee{" +
                    "firstName='" + firstName + '\'' +
                    ", employeeId=" + employeeId +
                    '}';
```

This example has three services: `EmployeeHiringService`, `BenefitsService`, and `PayrollService`.
These services are inproc services. QBit supports WebSocket, HTTP and REST remote services as well, but for now, let's focus on inproc services. If you understand inproc then you will understand remote.
The `EmployeeHiringService` actually fires off the events to the other two services:

####The EmployeeHiringService

```java
public class EmployeeHiringService {
        public void hireEmployee(final Employee employee) {
            int salary = 100;
            System.out.printf("Hired employee %s\n", employee);
            //Does stuff to hire employee
            //Sends events
            final EventManager eventManager = 
                              serviceContext().eventManager();
            eventManager.send(NEW_HIRE_CHANNEL, employee);
            eventManager.sendArray(PAYROLL_ADJUSTMENT_CHANNEL, 
                                                employee, salary);
        }
    }
```

In this example we are using the services within QBit doing that will give us a alot of advantages; the events come into the same queue that handles the method calls so the events method calls are thread safe. Everything comes in on the same thread, events and methods. To wire off the services into qbit, it is very simple you just do the following:

####Wire the EmployeeHiringService into QBit

```java
EmployeeHiringService employeeHiring = new EmployeeHiringService();
Service employeeHiringService = serviceBuilder()
                .setServiceObject(employeeHiring)
                .setInvokeDynamic(false).build();
```

When working inside of a QBit Service, you can access the event manager using `serviceContext().eventManager()`. If you access it this way, the flushing is taken care of for you. Flushing messages to other services in batches helps with the performance. You have to flush after you use a client proxy. The `eventManager()` method returns a client proxy. When running inside of QBit, you do not have to flush, it is done for you at the time when/where you will get the most performance out of the system. This is what allows the event manager to send so many messages in such a short period of time. Not only send the messages but en-queue them onto other service queues.

Notice for the `EmployeeHiringService` that we call `sendArray` so we can send the employee and his salary. The listener for `PAYROLL_ADJUSTMENT_CHANNEL` will have to handle both an employee and an int that represents the new employee salary.

The `BenefitsService` listens for new employees being hired so it can enroll them into the benefits system. The `@OnEvent` annotation is an alternative to `@Listen`, you can also use the later:

####The BenefitService

```java
public class BenefitsService {
        @OnEvent(NEW_HIRE_CHANNEL)
        public void enroll(final Employee employee) {
            System.out.printf("Employee enrolled into benefits system employee %s %d\n",
                    employee.getFirstName(), employee.getEmployeeId());
        }
    }
```

`employee` is the Employee object from the EmployeeHiringService. so you can get your benefits.
As i showed you before; here we create the objects and  wire all the services into the QBit queuing apparatus.

####Creating objects and wiring the services into QBit

```java
EmployeeHiringService employeeHiring = new EmployeeHiringService();
        PayrollService payroll = new PayrollService();
        BenefitsService benefits = new BenefitsService();
        Service employeeHiringService = serviceBuilder()
                .setServiceObject(employeeHiring)
                .setInvokeDynamic(false).build();
        Sys.sleep(100);
        Service payrollService = serviceBuilder()
                .setServiceObject(payroll)
                .setInvokeDynamic(false).build();
        Sys.sleep(100);
        Service employeeBenefitsService = serviceBuilder()
                .setServiceObject(benefits)
                .setInvokeDynamic(false).build();
```

The objects `employeeHiringService`, `payrollService`, `employeeBenefitsService` are now QBit services.
To start things off, you need to get a client proxy to the `EmployeeHiringService` using the `employeeHiringService`.
Also to invoke a method on a QBit service, you want to get a client proxy. A client proxy will send messages to a service. The service will get those messages as method calls.
Every call is sent over a high-speed internal inproc queue. You can also use a client proxy to talk to QBit over WebSockets.
To create a proxy you use the createProxy method of Service:

####Create the proxy
```java
EmployeeHiringServiceClient employeeHiringServiceClientProxy = 
employeeHiringService.createProxy(EmployeeHiringServiceClient.class);
```

Now that we created our proxy, we can send messages to it. Here the client proxy is used to hire `Fadi` with an ID number of 1.

####Hiring Fadi

```java
employeeHiringServiceClientProxy.hireEmployee(new Employee("Fadi", 1));
```

Every so often, we have to flush calls to the client proxy.
The client proxy will flush calls every time the queue batch size is met. So if the queue batch size was set to 5, then it would flush every five calls. But no matter, when you are done making calls, you should flush the calls as follows:

####Flushing the calls

```java
  flushServiceProxy(employeeHiringServiceClientProxy);
```

If you were making calls to a service in a tight loop, you may want to flush every ten calls or every 100 calls. Or you may want to flush related calls.
If you set the batch size to 1, then every method calls is flushed, but this hampers performance.
If you use the event manager service, it will get auto flushed for you but in an extremely performant way. We may provide similar support for injected client proxies into a service.
Now we are all done. But you know how apps are. Later someone decides to create a community outreach program. Now what?
Simple enough, we just add another service to listen to the new hire event channel.
First we define our POJO:

#### VolunteerService 

```java
public class VolunteerService {
        @OnEvent(NEW_HIRE_CHANNEL)
        public void invite(final Employee employee) {
            System.out.printf("Employee will be invited to the community outreach program %s %d\n",
                    employee.getFirstName(), employee.getEmployeeId());
        }
    }
```
So now we have our new service.
Let's wire it in:

####Wiring VolunteerService into QBit 
```java
VolunteerService volunteering = new VolunteerService(); 
Service volunteeringService = serviceBuilder()
                .setServiceObject(volunteering)
                .setInvokeDynamic(false).build();
```

To get the code for this example and every example in this tutorial:

```bash
git clone https://github.com/MammatusTech/QBit-Microservices-Course.git
```

####To run this example

```bash
cd ~/event-bus-system-qbit

gradle runEventBusEmployee 
```

You should get the following:

```bash
Hired employee Employee{firstName='Fadi', employeeId=1}
Employee added to payroll  Fadi 1 100
Employee enrolled into benefits system employee Fadi 1
Employee will be invited to the community outreach program Fadi 1
```

Now our new employee is hired, added to the payroll system, enrolled into benefits and are invited to our community outreach program. 

##Conclusion 



 