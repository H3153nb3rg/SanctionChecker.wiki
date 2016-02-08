## SanctionChecker Configuration

configuration is based on Spring IOC so all spring rules apply to the engine configuration!

the configuration is split in several modules which might be adapted/enhanced used alternativly or combined based on the desired target screnario. 
All the sections will be discussed in detail to get a feeling on how things interact or configuration depends  

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
	
    <!-- GLOBAL CONFIG -->
    <import resource="SanctionChecker-GLOBAL.xml" />
       
    <!-- STREAM CONFIG -->
    <import resource="SanctionChecker-Stream-SEPA.xml" />
   		
    <!-- QUEUE CONFIG -->
    <import resource="SanctionChecker-Queues-File.xml" />
		   
    <!-- WATCHLIST CONFIG -->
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
```xml
<bean id="StreamConfigSEPA" class="at.jps.sanction.domain.swift.StreamConfig" scope="singleton" lazy-init="true">
	
			<!-- fields & fuzziness -->
		
		<property name="minTokenLen" value="2"/>
		<property name="minRelVal" value="79"/>
		<property name="minAbsVal" value="60"/>		
		<property name="fuzzyVal" value="20"/>		
		
		<property name="checkFields" value="/Nm,/Ctry,/IBAN,/BIC,/AdrLine"/>		
		<property name="BICFields" value="/BIC"/>		
		<property name="fuzzyFields" value="/Nm,/AdrLine"/>		
		
	</bean>
```
 