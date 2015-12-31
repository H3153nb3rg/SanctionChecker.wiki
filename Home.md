# SanctionChecker
---> under construction  

***

## About

### General Info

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

if not explicity passed _SanctionChecker.xml_ is searched in classpath  

**SanctionChecker**  
Configuration Root node for the analysis engine. All the to be used streams and the set of watchlists for analysis have to be provided.  
 
    `<bean id="SanctionChecker" class="at.jps.sanction.core.Checker" init-method="initialize" destroy-method="close"  lazy-init="true">   `
		`<property name="listConfig">  `
			`<ref local ="ListConfig"/>  `
		`</property>  `
   		`<property name="streamManagers" >  `
		    `<list>  `
		    	`<ref local="StreamManagerSwift"/>      `
		    `</list>		 	`
		`</property>  `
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

 

### Startup & Parametrisation





