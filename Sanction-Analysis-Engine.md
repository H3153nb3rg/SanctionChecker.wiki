# SanctionChecker

SanctionChecker provides a convenient / extensible / adaptable and complete flexible way to cover the workflow of message analysis (automated bulk) and case managemant ( selective manual).  
Can be easily adapted with specific implementations for ( analysis / hit manangement and optimization).  
The current implementation is focussed on sanction screening in financial transaction screening context.


***

## About

Provides as frameworking toolset with generic approach for analysis of patterns in given messages.  
Available implementation focussed on financial transaction analysis (SWIFT & SEPA transactions). 

### General Info

## Engine overview

![architectual overview](https://raw.githubusercontent.com/H3153nb3rg/SanctionChecker/master/SanctionChecker/tools/Overview.png)

## Processing overview

![architectual overview](https://raw.githubusercontent.com/H3153nb3rg/SanctionChecker/master/SanctionChecker/tools/MessageProcessing.png)


### Config

In this chapter we will discuss the several sections of configuration as they appeare in the configuration file

general terms used later one

1. **Stream**
A Stream in our context is a logical clustered technical group of functionality around a specific topic. Where specific handling of the artefacts at parsing or visualisation time is needed. Basically - as we deal with fincancial transaction at the moment we define one stream for _swift_ and another for _sepa_ transactions.
Both need special treatment during their livetime, and therefore we keep them distinct.  
    
1. **Watchlist**
In general just a list of structured tokens. As we get into detail we will discuss the common structure used by the framework.

1. **Referencelists**

Simple Key Value Pair lists - commonly used for translation and lookup

see [Watchlist details](https://github.com/H3153nb3rg/SanctionChecker/wiki/Watchlists,-Reference-Lists#watchlists)


***


#### Spring Config

if not explicity passed the core configuration file _SanctionChecker.xml_ is searched in classpath  

see [Configuration details](https://github.com/H3153nb3rg/SanctionChecker/wiki/Configuration-Details#sanctionchecker-configuration)


### Startup & Parametrisation SanctionChecker

for JMX Support for Checker add the following VM defines
  
 -Xms512m -Xmx2548m -XX:MaxPermSize=256m -XX:MaxNewSize=256m  
 -Dorg.apache.activemq.SERIALIZABLE_PACKAGES=java.lang,java.util,org.apache.activemq,at.jps.sanction  
 -Dcom.sun.management.jmxremote  
 -Dcom.sun.management.jmxremote.local.only=false  
 -Dcom.sun.management.jmxremote.authenticate=false  
 -Djava.rmi.server.hostname=localhost  
 -Dcom.sun.management.jmxremote.ssl=false  
 -Dcom.sun.management.jmxremote.port=1617  
 -DCHECKER_CONFIG_PATH=C:/Temp/SanctionTest/config  <-- PATH TO CONFIGURATION FILES
 -DCHECKER_LOG_PATH=C:/Temp/SanctionTest/logs       <-- PATH TO Log4J OUTPUT
  at.jps.sanction.core.Checker SanctionChecker-Tiny.xml <-- PARAMETER: FILENAME OF SPRING CONFIG FILE



