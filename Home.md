Welcome to the Java-Challange wiki!

In order to transfer funds between account , i have created mapping in controller "AccountsController" i.e
/v1/accounts/{fromAccId}/{toAccId}/{value}

1. fromAccId is the account id  from which we want transfer

2. toAccId is the account id in which we want to deposit 

2. value is the amount/cash 

## Production Readiness Things for microservices application:
 Production Readiness Things:--->
The  below points are some day to day activity  which have to follow in mkicroservive world, these are the cultural practices which create strong and reliable system. 

1. Automated CI/CD pipeline
     each and every day developers given multiple changes and that changes get push to git repositoery so every build hase to be get triggered in respective environment (devqa,l&p,prepod,uat,prod) as well , The automated CI/CD pipeline have major role for this activity.The automated build pipeline gives us flexibility to push the chnges frequntally  and you will get result frequentally whether your build is breaking or not , if something goes wrong the notifaction needs to be send to respective team member and broken build should get fixed quickly.That way we can do development fast and then we can deliever feature in production very fast.

2. automation test case(cucumber test case for api) enabled on CI/CD pipeline.
The api automation have visibility to your feature, the cucumber features file have multiplke snarios and each snarios have stef definition and that have some meaning for your business use cases if your smoke test(cucumber test case ) get failed means some business logic has got changed or broken and need to review that things again and based on that either you have to fix the cucumber test cases if business requirement has changed or code needs to be changed  if existing business use case has broken. The beauty of this api automation is the feature file is understable by your business team as well.just we can send the cucumber reports that is very nice in terms of grap and aggregated view.

3. load/performance/scalability/stabiity script should  be enabled in CI/CD peline

4. Tracibility metrics should get enabled with springboot or Zepkin

5. desired logging enabledment(enabled in splunk or ELK)

6.monitoring tool enabled to monitor applications behaviour.

7. Casgcade failure handling using CircuitBreaker Pattern (using netflix hystrix library)

8. Mature devops team

Production Reeadiness Standaers:

Stability
reliability
scalability
fault-tolerance
performance
monitoring
documentation
