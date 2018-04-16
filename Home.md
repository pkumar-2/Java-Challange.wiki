Welcome to the Java-Challange wiki!

  @Test
    public void balanceTrfTestt() throws Exception {
        String custOneAccId = "Id-" + System.currentTimeMillis();
        Account account = new Account(custOneAccId, new BigDecimal("123.45"));
        this.accountsService.createAccount(account);


        String custTwoAccId = "Id-" + System.currentTimeMillis();
        Account account1 = new Account(custTwoAccId, new BigDecimal("123.45"));
        this.accountsService.createAccount(account1);

        this.mockMvc.perform(get("/v1/accounts/" +  custOneAccId+"/"+custTwoAccId+"/"+"10.5"))
                .andExpect(status().isOk())
                .andExpect(content().string(
                        containsString("Your transaction has been done, please find transaction number")
                ));
    }

In order to transfer funds between account , i have created mapping in controller "AccountsController" i.e
/v1/accounts/{fromAccId}/{toAccId}/{value}

1. fromAccId is the account id  from which we want transfer

2. toAccId is the account id in which we want to deposit 

2. value is the amount/cash 

# Production Readiness Activities
  > The  below points are some day to day activity  which have to follow in microservice world, these are the cultural practices which create strong and reliable system. 
 1. Automated CI/CD pipeline  & DevOps culture
     * each and every day developers given multiple changes and that changes get push to git repositoery so every build hase to be get triggered in respective environment (devqa,l&p,prepod,uat,prod) as well , The automated CI/CD pipeline have major role for this activity.The automated build pipeline gives us flexibility to push the chnges frequntally  and you will get result frequentally whether your build is breaking or not , if something goes wrong the notifaction needs to be send to respective team member and broken build should get fixed quickly.That way we can do development fast and then we can deliever feature in production very fast.
     * There is no way to talk about DevOps without talking about Continuous Delivery (CD). Without it, we could not even talk about DevOps culture. In Continuous Delivery, one of the foundations is Continuous Testing, where we must test all the stages of our development (pipeline) with an initial recommendation applied to unit tests and automated acceptance.
Continuous Delivery enables joint roles between Development, QA, and Operations. An example of evidence-focused collaboration for these roles is:
       * Development + QA: Build, Deploy and Test automation at various levels
       * QA + Operations: Test Automation and Continuous Feedback through test executions, as well as sanity test executions
       * Operations + Development: Automated provisioning of machines/containers required for testing at any level.

  2. Functional and automation test case(cucumber test case for api) enabled on CI/CD pipeline.
     * Functional testing of a microservice guarantees the quality of the intended requirement. However, a best-in-class application undergoes functional, performance and security tests.
     * The api automation using cucumber is an extension of finctional testing.
The api automation have visibility to your feature, the cucumber features file have multiplke snarios and each snarios have stef definition and that have some meaning for your business use cases if your smoke test(cucumber test case ) get failed means some business logic has got changed or broken and need to review that things again and based on that either you have to fix the cucumber test cases if business requirement has changed or code needs to be changed  if existing business use case has broken. The beauty of this api automation is the feature file is understable by your business team as well.just we can send the cucumber reports that is very nice in terms of grap and aggregated view.

 3. load/performance/scalability/stabiity script should  be enabled in CI/CD peline
    * Each microservice needs to be thoroughly performance tested and validated to determine the application stability and elasticity. This ensures the microservice can handle a high amount of event traffic and the application can qualify as a best-in-class product.
 4. Tracibility metrics 
     * should get enabled with springboot or we can use Zepkin
 5. desired logging enabledment(enabled in splunk or ELK)
 6. monitoring tool enabled to monitor applications behaviour
     * Amazon CloudWatch is a monitoring service for AWS cloud resources and the applications that run-on AWS.

# Production Readiness Standaers:
 1. Reliability,Stability,fault-tolerance,Cascade failure preventions
     * Netflix’s Hystrix library provides an implementation of the Circuit Breaker pattern: when we apply a circuit breaker to a method, Hystrix watches for failing calls to that method, and if failures build up to a threshold, Hystrix opens the circuit so that subsequent calls automatically fail. While the circuit is open, Hystrix redirects calls to the method, and they’re passed on to our specified fallback method.

     *  Spring Cloud Netflix Hystrix looks for any method annotated with the @HystrixCommand annotation, and wraps that method in a proxy connected to a circuit breaker so that Hystrix can monitor it. 

     *  Fault Tolerance is a Requirement, Not a Feature

     * The Netflix API receives more than 1 billion incoming calls per day which in turn fans out to several billion outgoing calls (averaging a ratio of 1:6) to dozens of underlying subsystems with peaks of over 100k dependency requests per second.

 2. Performance 
     * in a microservices-based architecture, there is a need to performance test all the individual components of an     application — the microservice, API, database, web application and also the application as a whole. The performance tests of these individual components lay the foundation for the overall application performance.
        * Tools:
             * JMeter 
                 * A java application designed to load test functional behavior and measure performance of an  application under test.
We can run jmeter script on l&p environment under CI/CD pipeline 
     
  3. Scalability
      * A production-ready microservice is scalable and performant. A scalable, performant microservice is one that is driven by efficiency, one that can not only handle a large number of tasks or requests at the same time, but can handle them efficiently and is prepared for tasks or requests to increase in the future.