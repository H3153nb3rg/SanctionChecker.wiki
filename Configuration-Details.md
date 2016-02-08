## SanctionChecker Configuration

configuration is based on Spring IOC so all spring rules apply to the engine configuration!

the configuration is split in several modules which might be adapted/enhanced used alternativly or combined based on the desired target screnario. 
All the sections will be discussed in detail to get a feeling on how things interact or configuration depends  

`<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">`
	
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
    	
    
`</beans>`

# SanctionChecker-GLOBAL
This file contains - as the name implies global configuration items which are to be provided only once per installation.

**## SanctionChecker**  

Configuration Root node for the analysis engine. All the to be used streams and the set of watchlists for analysis have to be provided.  
 
    `<bean id="SanctionChecker" class="at.jps.sanction.core.Checker" init-method="initialize" destroy-method="close"  lazy-init="true">   `
		`<property name="listConfig">  `
			`<ref local ="ListConfig"/>  `
		`</property>  `
   		`<property name="streamManagers" >  `
		    `<list>  `
		    	`<ref local="StreamManagerSwift"/>      `
		    `</list>		 	`
		`</property>`
    `</bean>`

 
**ListConfig**  
Lists all Wachlists, RefrenceLists and ValueLists to be used during analysis for ALL active streams!  Provide Bean Names that are defined in the used spring configuration file.  

    ` <bean id="ListConfig" class="at.jps.sanction.core.ListConfigHolder" init-method="initialize" scope="singleton">`   
		`<property name="watchLists" >`  
			`<list>`  
				`<ref local="OFACList"/>    `  
				`<ref local="EUList"/>`  
				`<ref local="INDSANList"/>`  
				`<ref local="DowJonesList"/>`  
			`</list>			`  
		`</property>`  
		`<property name="referenceLists" >`  
			`<list>`  
  	 		`<ref local="CountryList"/>    `  
				`<ref local="CurrencyList"/>`  
				`<ref local="BICList"/>`  
				`<ref local="NCCTList"/>`  
			`</list>			`  
		`</property>` 							
		`<property name="valueLists" >`  
			`<list>`  
				`<ref local="SWList"/>    `  
				`<ref local="NSWHList"/>`  
				`<ref local="IAList"/>`  
			`</list>			`  
		`</property>  `
    `</bean>`

**StreamConfig**  
Stream specific configuration options used during analysis (this configuration can be stream specific).
Thresholds for fuzzy text search, basically generic (depending on the provided implementation) in our case financial transaction fields to be analyzed are listed. 

    `<bean id="StreamConfigSwift" class="at.jps.sanction.domain.swift.StreamConfig" scope="singleton" lazy-init="true">`  
		`<!-- fields & fuzziness -->`	
		`<property name="minTokenLen" value="2"/>`  
		`<property name="minRelVal" value="79"/>`  
		`<property name="minAbsVal" value="60"/>`  
		`<property name="fuzzyVal" value="20"/>`  		
		`<property name="checkFields"  value="20,21R,23B,28D,32A,32B,33B,50K,53A,56A,57A,58A,59A,59,70,71A,KS,KH,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA,50F,59F"/>`
		`<property name="BICFields"   value="53A,56A,57A,58A,59A,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA"/>`  
		`<property name="fuzzyFields"  value="20,21R,23B,28D,32A,32B,33B,50K,53A,56A,57A,58A,59A,59,70,71A,KS,KH,KOA,BBA,ABD,DCA,DSA,ZHA,ABA,UBA,50F,59F"/>`       `  </bean>`  

  
 