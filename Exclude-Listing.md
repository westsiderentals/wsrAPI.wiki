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


#Clear Excluded Listing  
http://www.westsiderentals.com/api/clearExcludedListing.cfc?wsdl  
delete listing from excluded listing
+ Request 
```sh

Sample Page
http://www.westsiderentals.com/api/testclearexcludelisting.cfm

Test content on the page
<cfsetting requesttimeout="3600">

<cfinvoke method="clearExcludeListing" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/clearexcludedListing.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="listing_id" value="6133724">	
	<cfinvokeargument name="member_id" value="6133724">
	<cfinvokeargument name="secretShake" value="secretShake">
</cfinvoke>

<h1>Raw Data</h1>

<cfdump var="#rawXMLoutput#">
```

+ Response 
```sh
success
```



# Get Excluded Listings
http://www.westsiderentals.com/api/getExcludedListings.cfc?wsdl  
get all excluded listings

+ Request 
```sh
Completed, see below

Sample Page
http://www.westsiderentals.com/api/testExcludedListings.cfm

Test content on the page
<cfsetting requesttimeout="3600">

<cfinvoke method="getExcludedListings" returnvariable="rawXMLoutput1" webservice="http://www.westsiderentals.com/api/getExcludedListings.cfc?wsdl" refreshwsdl="yes">    
    <cfinvokeargument name="member_id" value="4583270">
    <cfinvokeargument name="secretShake" value="secretShake">    
</cfinvoke>

<h1>Raw Data</h1>

<cfdump var="#rawXMLoutput1#">
```

+ Response 
```sh
success
```
