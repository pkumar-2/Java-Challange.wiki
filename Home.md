Welcome to the Java-Challange wiki!

In order to transfer funds between account , i have created mapping in controller "AccountsController" i.e
/v1/accounts/{fromAccId}/{toAccId}/{value}

1. fromAccId is the account id  from which we want transfer

2. toAccId is the account id in which we want to deposit 

2. value is the amount/cash 

## Production Readiness Things for microservices application:
  1. spring boot actuator

In the quest for giving you production readiness, Spring created Actuator. For a truly production ready application you need to be able to look into the application beyond whatever user faced interface your application is serving.
One of those things are health checks, which are pretty easy to create yourself.


  static void checkApplicationHealth(ConfigurableApplicationContext applicationContext) {
   
    ConfigurableEnvironment env = applicationContext.getEnvironment();
    ThreadContext.put("ACTIVE_PROFILE", env.getProperty("spring.profiles.active", "dev"));
    ThreadContext.put("APP_VERSION", env.getProperty("application.build.version", "0.0.0-default"));
   
 // check if system health is UP, otherwise shutdown

    LOGGER.info(STARTUP_HEALTH_CHECK);
    Health systemHealth = applicationContext.getBean(HealthEndpoint.class).health();
    if (Status.DOWN.equals(systemHealth.getStatus())) {
      ThreadContext.put("ERROR_DETAILS", systemHealth.toString());
      LOGGER.error(STARTUP_HEALTH_DOWN);
      ThreadContext.remove("ERROR_DETAILS");
      applicationContext.close();
      return;
    }
    LOGGER.info(STARTUP_HEALTH_UP);
    ThreadContext.clearAll();
  }


