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