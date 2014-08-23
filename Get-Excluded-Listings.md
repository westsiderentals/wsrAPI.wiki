# Get Excluded Listings
http://westsiderentals.com/api/getExcludedListings.cfc?wsdl  
get all excluded listings

+ Request 
```sh
Completed, see below

Sample Page
http://westsiderentals.com/api/testExcludedListings.cfm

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