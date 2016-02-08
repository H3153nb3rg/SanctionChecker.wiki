## SanctionChecker Configuration

configuration is based on Spring IOC so all spring rules apply to the engine configuration!

the configuration is split in several modules which might be adapted/enhanced used alternativly or combined based on the desired target screnario. 
All the sections will be discussed in detail to get a feeling on how things interact or configuration depends  

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
	
    <!-- GLOBAL CONFIG 1x -->
    <import resource="SanctionChecker-GLOBAL.xml" />
       
    <!-- STREAM CONFIG 1-n -->
    <import resource="SanctionChecker-Stream-SEPA.xml" />
   		
    <!-- QUEUE CONFIG 1-n -->
    <import resource="SanctionChecker-Queues-File.xml" />
		   
    <!-- WATCHLIST CONFIG 1x -->
    <import resource="SanctionChecker-WatchLists.xml" />
	
    <!-- GUI CONFIG -->
    <import resource="SanctionChecker-GUI.xml" />
        
</beans>
```

# SanctionChecker-GLOBAL
This file contains - global configuration items which are to be provided only once per installation.


## SanctionChecker

Configuration Root node for the analysis engine. A list of **streams** and the set of **watchlists **for analysis have to be provided.  

```xml
    <!-- Global Stream Definition -->
   <bean id="SanctionChecker" class="at.jps.sanction.core.Checker" init-method="initialize" destroy-method="close" lazy-init="true">
   
		<property name="listConfig">
			<ref local ="ListConfig"/>
		</property>
		
   		<property name="streamManagers" >
		    <list>
		    	<!-- ref bean="StreamManagerSwift"/ -->    
		    	<ref bean="StreamManagerSEPA"/>
		    </list>			
		</property>
   </bean>
```
 
## ListConfig
Lists all Wachlists, RefrenceLists and ValueLists to be used during analysis for ALL active streams!  Provide Bean Names that are defined in the used spring configuration file.  

```xml
   <!-- Global Watchlist Definition -->
   <bean id="ListConfig" class="at.jps.sanction.core.ListConfigHolder" init-method="initialize" scope="singleton">
   
		<property name="watchLists" >
			<list>
				<ref bean="OFACList"/>    
				<ref bean="EUList"/>
				<ref bean="INDSANList"/>
				<ref bean="FACPEP"/>
				<ref bean="FACSAN"/>
			</list>			
		</property>

		<property name="referenceLists" >
			<list>
				<ref bean="CountryList"/>    
				<ref bean="CurrencyList"/>
				<ref bean="BICList"/>
				<ref bean="NCCTList"/>
			</list>			
		</property>
							
		<property name="valueLists" >
			<list>
				<ref bean="SWList"/>    
				<ref bean="NSWHList"/>
				<ref bean="IAList"/>
			</list>			
		</property>	
   </bean>
```

# SanctionChecker-Stream  

stream specific configuration which covers the data in and output as well as the internal processing is configured here. 

Proposal: 
* Keep each Stream Configuration in its separate file and incude them in global config file. 
* Keep Names in each file unique (if use plan to use them in parallel)

## StreamConfig

contains global settings specific to this stream

```xml
<bean id="StreamConfigSEPA" class="at.jps.sanction.domain.swift.StreamConfig" scope="singleton" lazy-init="true">
	
			<!-- fields & fuzziness -->
		
		<property name="minTokenLen" value="2"/> <!-- minimal wordlength during anaysis shorter tokens are ignored -->
		<property name="minRelVal" value="79"/> <!-- lower percentage limit of fuzzy equalness  -->
		<property name="minAbsVal" value="60"/>		
		<property name="fuzzyVal" value="20"/>		
		
		<property name="checkFields" value="/Nm,/Ctry,/IBAN,/BIC,/AdrLine"/>  <!-- fieldnames to be checked depending on analyser implementation this can (as this that case) be substrings of fieldnames -->
		<property name="BICFields" value="/BIC"/>		
		<property name="fuzzyFields" value="/Nm,/AdrLine"/>		
		
	</bean>
```
 
## SanctionStreamManager

This section configures the processing part of the specific stream. Define number of in-, output and processing workers. Define binding to specific queue implementations - where queue behaviour is predefined ! 

```xml
  <bean id="StreamManagerSEPA" class="at.jps.sanction.domain.SanctionStreamManager" init-method="initialize" destroy-method="close" scope="singleton" lazy-init="true">

		<property name="streamName" value="SEPA"/>
		
		<property name="streamConfig">
			<ref bean="StreamConfigSEPA"/>
		</property>
   
		<property name="purgeQueuesOnStartup" value="true"/>
   
		<!-- workers counters -->
		
		<property name="nrWorkersInput" value="1"/>
		<property name="nrWorkersOutputHit" value="0"/>
		<property name="nrWorkersOutputNoHit" value="0"/>
		<property name="nrWorkersError" value="1"/>
		<property name="nrWorkersChecker" value="4"/>
		<property name="nrWorkersPostHit" value="1"/>
		<property name="nrWorkersPostNoHit" value="1"/>
				
		<!-- used queues -->
				
		<property name="inputQueue" >
			<ref bean="InputQueueFile"/>
		</property>
		
		<property name="defectQueue" >
			<ref bean="DefectQueueFile"/>
		</property>
		
		<property name="hitQueue" >
			<ref bean="HitQueueFile"/>
		</property>
		
		<property name="noHitQueue" >
			<ref bean="NoHitQueueFile"/>
		</property>
		
		<property name="postProcessHitQueue" >
			<ref bean="PostHitQueueFile"/>
		</property>
		
		<property name="postProcessNoHitQueue" >
			<ref bean="PostNoHitQueueFile"/>
		</property>

		<property name="txNoHitOptimizationListHandler" >   
   			<ref bean="OptiNoHitList"/>
		</property>
		
		<property name="txHitOptimizationListHandler" >   
   			<ref bean="OptiHitList"/>
		</property>
						
		<property name="noWordHitListHandler" >   
   			<ref bean="NoWordHitList"/>
		</property>
		
	</bean>

```
