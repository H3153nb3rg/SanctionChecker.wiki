# SanctionChecker Configuration

configuration is based on Spring IOC so all spring rules apply to the engine configuration!

the configuration is split in several modules which might be adapted/enhanced used alternativly or combined based on the desired target screnario. 
All the sections will be discussed in detail to get a feeling on how things interact or configuration depends  

## SanctionChecker

Configuration Root node for the analysis engine. A list of **streams** and the set of **watchlists **for analysis have to be provided.  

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

## SanctionChecker-GLOBAL
This file contains - global configuration items which are to be provided only once per installation.

```xml
    <!-- Global Stream Definition -->
   <bean id="SanctionChecker" class="at.jps.sanction.core.Checker" init-method="initialize" destroy-method="close" lazy-init="true" scope="singleton">
   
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
                <property name="txNoHitOptimizationListHandler">
			<ref bean="OptiNoHitList" />
		</property>

		<property name="txHitOptimizationListHandler">
			<ref bean="OptiHitList" />
		</property>

		<property name="noWordHitListHandler">
			<ref bean="NoWordHitList" />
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
	<!--  default field config    -->
    <bean id="defaultFieldConfig" class="at.jps.sanction.model.FieldCheckConfig" >
   		<property name="fieldName" value="default" />
   		<property name="fuzzy" value="true" />     
   		<property name="tokenLen" value="2" />
   		<property name="handleAsIBAN" value="false" />
   		<property name="handleAsBIC" value="false" />
   		<property name="entityType" value="Transport,Individual,Entity"/>  <!-- if supported this flags listentries see Entity -->
   		<property name="watchlists">
   		    <list>
   		        <value>OFAC</value>
   		        <value>EUList</value>
   		        <value>INDSAN</value>
   		        <value>FacPep</value>
   		        <value>FacSan</value>
   		    </list>    
   		</property>
		   		
    </bean>    
   
	<bean id="StreamConfigSwift" class="at.jps.sanction.domain.payment.StreamConfig" init-method="initialize" scope="singleton" lazy-init="true">
	
		<!-- fields & fuzziness    -->
		<!-- mapping to watchlists -->
		<!-- BICCode check etc     -->
		<property name="fieldsToCheck">
		    <list>		        
		        <!-- global setting for all fields not explicitly mentioned -->
		        <bean class="at.jps.sanction.model.FieldCheckConfig"  parent="defaultFieldConfig" >
		       		<property name="fieldName" value="default" />		       		
		        </bean>    
		        		        
		        <bean class="at.jps.sanction.model.FieldCheckConfig"  parent="defaultFieldConfig" > <!-- BIC fields -->
		       		<property name="fieldName" value="53A,56A,57A,58A,59A,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA" />
		       		<property name="handleAsBIC" value="true" />
		        </bean>    
		        
		        <bean class="at.jps.sanction.model.FieldCheckConfig"  parent="defaultFieldConfig" > <!-- standard fields -->
		       		<property name="fieldName" value="20,21R,23B,28D,32A,32B,33B,50K,53A,56A,57A,58A,59A,59,70,71A,KS,KH,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA,50F,59F" />		       		
		        </bean>    
		        		        		        
		    </list>
		</property>
		
		<property name="minTokenLen" value="2"/>
		<property name="minRelVal" value="79"/>
		<property name="minAbsVal" value="60"/>		
		<property name="fuzzyVal" value="20"/>		
		
		<property name="checkFields" value="20,21R,23B,28D,32A,32B,33B,50K,53A,56A,57A,58A,59A,59,70,71A,KS,KH,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA,50F,59F"/>		
		<property name="BICFields" value="53A,56A,57A,58A,59A,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA"/>		
		<property name="fuzzyFields" value="20,21R,23B,28D,32A,32B,33B,50K,53A,56A,57A,58A,59A,59,70,71A,KS,KH,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA,50F,59F"/>		
		
		
		<!-- Queues that will be used by GUI application -->
		<!-- ALL KEYS HAVE TO BE FILLED !! -->
		<property name="queues">
		    <map>
		        <entry key="inQueue" value-ref="InputQueue"/>
		        
		        <entry key="hitQueue" value-ref="HitQueue"/>
		        <entry key="noHitQueue" value-ref="NoHitQueue"/>
		        
		        <!--  for 4AP not used by now -->
		        <entry key="postProcessHitQueue" value-ref="PostHitQueue"/>
		        <entry key="postProcessNoHitQueue" value-ref="PostNoHitQueue"/>
		        
		        <entry key="finalNoHitQueue" value-ref="FinalNoHitQueue"/>
		        <entry key="finalHitQueue" value-ref="FinalHitQueue"/>
		        
		        <entry key="backlogQueue" value-ref="BacklogQueue"/>
		        
		    </map>
		</property>
		
	</bean>
```
 
## SanctionStreamManager

This section configures the processing part of the specific stream. Define number of in-, output and processing workers. Define binding to specific queue implementations - where queue behaviour is predefined ! 

```xml
   <bean id="StreamManagerSwift" class="at.jps.sanction.domain.payment.PaymentStreamManager" init-method="initialize" destroy-method="close" scope="singleton" lazy-init="true">

		<property name="streamName" value="Swift"/>
		
		<property name="streamConfig">
			<ref bean="StreamConfigSwift"/>
		</property>
   
		<!-- workers -->
		<!-- can almost be individually defined-->
		<property name="workers" >
			<list>
				<!-- bring msgs from filesystem into system -->
				<ref bean="InputProcessor"/>    
				
				<!-- hit analysis / in parallel = 4 times defined -->
				<ref bean="MessageAnalyser"/>
				<ref bean="MessageAnalyser"/>
				<ref bean="MessageAnalyser"/>
				<ref bean="MessageAnalyser"/>
				
				<!-- analyse results -->
				<ref bean="PostProcessorHit"/>
				<ref bean="PostProcessorNoHit"/>

				<!-- document result -->
				<ref bean="OutputProcessorHit"/>
				<ref bean="OutputProcessorNoHit"/>
				
				<!-- collect unparsable msgs -->
				<ref bean="ErrorProcessor"/>
				
			</list>			
		</property>
			
	</bean>

```
## Individual Worker Configuration

Each Worker should be defined with input and output queue 

```xml
   <!-- -->
   <!-- workers -->
   <!-- defined in order of processing -->
   
   <!-- InputProcessor             -->
   <!-- Task: bring msgs into the system -->
   
	<bean id="InputProcessor" class="at.jps.sanction.core.io.file.FileInputWorker" init-method="initialize" destroy-method="close" scope="prototype">
		 <!-- this implementation reads file based transactions and puts thems into the system -->
		 
		 <!-- implementation specific properties.. -->
		<property name="path" value="${Input.Folder}\swift"/>
		<property name="pattern" value="*.txt"/>
		<property name="sleepMillisBetween" value="10000"/>
		
		<property name="fileParser" >
			<ref bean="FileParser"/>
		</property>

		<!-- Queue to put parsed msg to -->
		<property name="inputQueue" >
			<ref bean="InputQueue"/>
		</property>	

		<!-- Queue to put defect msg to -->
		<property name="defectQueue" >
			<ref bean="DefectQueue"/>
		</property>	
		
	</bean>

	<bean id="FileParser" class="at.jps.sanction.domain.payment.swift.SwiftFileParser" scope="prototype">
		<!-- parses swift messages for later analysis -->
	</bean>

	
	<!-- AnalyserProcessor               -->
	<!-- Task: analyse msgs / group hits -->
	<bean id="MessageAnalyser" class="at.jps.sanction.domain.payment.swift.SwiftAnalyzer" init-method="initialize" destroy-method="close" scope="prototype">
		<property name="sleepMillisBetween" value="100"/>
		
		<!-- Queue read msg from -->
		<property name="inputQueue" >
			<ref bean="InputQueue"/>
		</property>	

		<!-- Queue write msgs with hits -->
		<property name="hitQueue" >
			<ref bean="HitQueue"/>
		</property>	
		
		<!-- Queue write msgs without hits -->
		<property name="noHitQueue" >
			<ref bean="NoHitQueue"/>
		</property>	

		<!-- Queue write defect msgs without hits -->
		<property name="defectQueue" >
			<ref bean="DefectQueue"/>
		</property>	
				
	</bean>

	<!-- Human Processors  (GUI)    -->
	

	<!-- PostProcessors             -->
	<!-- Task: analyse user results 
	and bring msg out of the system -->
	
	<bean id="PostProcessorHit" class="at.jps.sanction.domain.payment.swift.worker.SwiftPostHitWorker" init-method="initialize" destroy-method="close" scope="prototype">
	
		<!-- Queue read processed msgs -->
		<property name="inQueue" >
			<ref bean="FinalHitQueue"/>
		</property>	

		<!-- Queue write msgs -->
		<property name="outQueue" >
			<ref bean="OutHitQueue"/>
		</property>	
	
	</bean>
	
	<bean id="PostProcessorNoHit" class="at.jps.sanction.domain.payment.swift.worker.SwiftPostNoHitWorker" init-method="initialize" destroy-method="close" scope="prototype">
	
		<!-- Queue read processed msgs -->
		<property name="inQueue" >
			<ref bean="FinalNoHitQueue"/>
		</property>	

		<!-- Queue write msgs -->
		<property name="outQueue" >
			<ref bean="OutNoHitQueue"/>
		</property>	
		
	</bean>
	
	
	<bean id="OutputProcessorHit" class="at.jps.sanction.core.io.file.FileOutputWorker" init-method="initialize" destroy-method="close" scope="prototype">
	
		<property name="path" value="${Output.Folder}\swift"/>
		<property name="sleepMillisBetween" value="0"/>
	
		<property name="inQueue" >
			<ref bean="OutHitQueue"/>
		</property>	
	
	</bean>

	<bean id="OutputProcessorNoHit" class="at.jps.sanction.core.io.file.FileOutputWorker" init-method="initialize" destroy-method="close" scope="prototype">
	
		<property name="path" value="${Output.Folder}\swift"/>
		<property name="sleepMillisBetween" value="0"/>
	
		<property name="inQueue" >
			<ref bean="OutNoHitQueue"/>
		</property>	
	
	</bean>
		
	<bean id="ErrorProcessor" class="at.jps.sanction.core.io.file.FileOutputWorker" init-method="initialize" destroy-method="close" scope="prototype">
		<!-- property name="filename" value="C:\\temp\\SanctionTest\\out\\swift\outfile.txt"/ -->		
		<property name="path" value="${Output.Folder}\swift"/>
		<property name="sleepMillisBetween" value="0"/>
		
		<!-- Queue read defect msgs -->
		<property name="inQueue" >
			<ref bean="DefectQueue"/>
		</property>	
		
	</bean>
```

#SanctionChecker-Queues

Defines all queues used at runtime, their implementation class and name

```xml
<!-- Queue Definitions -->
	
	<bean id="GloablFileQueueConfig" abstract="true" init-method="initialize" destroy-method="close">
		<property name="basePath" value="${Queue.Folder}\\swift"/>
		<property name="capacity" value="1234"	   	 />		
		<property name="streamName" value="swift"/>		
		<property name="purgeQueuesOnStartup" value="true"/>
	</bean>
	
	<bean id="InputQueue" class="at.jps.sanction.core.queue.file.FileInputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="InputQueue"/>		
	</bean>
	
	<bean id="DefectQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="DefectQueue"/>		
	</bean>
	
	<bean id="HitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="HitQueue"/>		
	</bean>
	
	<bean id="NoHitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="NoHitQueue"/>		
	</bean>
	
	<bean id="PostHitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="PostHitQueue"/>		
	</bean>
	
	<bean id="PostNoHitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="PostNoHitQueue"/>		
	</bean>
	
	<bean id="FinalNoHitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="FinalNoHitQueue"/>		
	</bean>
	
	<bean id="FinalHitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="FinalHitQueue"/>		
	</bean>
	
	<bean id="OutNoHitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="OutNoHitQueue"/>		
	</bean>
	
	<bean id="OutHitQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="OutHitQueue"/>		
	</bean>
	
	<bean id="BacklogQueue" class="at.jps.sanction.core.queue.file.FileOutputQueue" init-method="initialize" destroy-method="close" parent="GloablFileQueueConfig" scope="singleton" lazy-init="true">		
		<property name="name" value="BacklogQueue"/>		
	</bean>
		
	
    <bean id="JMXAMQClientAdapter" class="at.jps.sanction.core.monitoring.jmx.JMXAMQClient" scope="singleton" lazy-init="true">		
		<property name="JMXServerUrl" value="service:jmx:rmi:///jndi/rmi://localhost:1616/jmxrmi"/>		
		<property name="objectName" value="org.apache.activemq:BrokerName=localhost,Type=Broker"/>		
	</bean>
	
    <bean id="JMXClientAdapter" class="at.jps.sanction.core.monitoring.jmx.JMXClient"  scope="singleton" lazy-init="true">		
		<property name="JMXServerUrl" value="service:jmx:rmi:///jndi/rmi://localhost:1234/jmxrmi"/>		
		<property name="objectName" value="Embargo:name=Queues"/>		
	</bean>
```