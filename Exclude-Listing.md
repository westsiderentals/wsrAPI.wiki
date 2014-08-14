#Exclude Listing  
http://www.westsiderentals.com/api/excludeListing.cfc?wsdl  
mark listing from appearing to user
+ Request 
```sh
Completed this new API to Exclude listings

Sample Page
http://www.westsiderentals.com/api/testExcludeListing.cfm

Test content on the page
<cfsetting requesttimeout="3600">

<cfinvoke method="excludeListing" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/excludeListing.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="listing_id" value="6133724">	
	<cfinvokeargument name="member_id" value="6133724">
	<cfinvokeargument name="secretShake" value="secretShake">
</cfinvoke>
```

+ Response 
```sh
success
```
