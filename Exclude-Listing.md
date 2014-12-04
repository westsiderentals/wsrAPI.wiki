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

+ Full Request Exclude Listing
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <excludeListing>
         <listing_id>1151572</listing_id>
         <member_id>5076712</member_id>
         <secretShake>secretShake</secretShake>
      </excludeListing>
   </soap:Body>
</soap:Envelope>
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

+ Full Request Clear Listing
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <clearExcludeListing>
         <listing_id>1151572</listing_id>
         <member_id>5076712</member_id>
         <secretShake>secretShake</secretShake>
      </clearExcludeListing>
   </soap:Body>
</soap:Envelope>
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

+ Full Request getExcludedListings
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <getExcludedListings>
         <secretShake>secretShake</secretShake>
         <member_id>5076712</member_id>
      </getExcludedListings>
   </soap:Body>
</soap:Envelope> 
```

+ Full Response getExcludedListings
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope>
    <soapenv:Body>
        <ns1:getExcludedListingsResponse soapenv:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
            <getExcludedListingsReturn xsi:type="ns2:QueryBean">
                <columnList soapenc:arrayType="xsd:string[8]" xsi:type="soapenc:Array">
                    <columnList xsi:type="xsd:string">LISTING_ID</columnList>
                    <columnList xsi:type="xsd:string">PROPERTY_ID</columnList>
                    <columnList xsi:type="xsd:string">BEDROOM_TYPE_ID</columnList>
                    <columnList xsi:type="xsd:string">BATHROOM_TYPE_ID</columnList>
                    <columnList xsi:type="xsd:string">ORIG_PHOTO_URL</columnList>
                    <columnList xsi:type="xsd:string">LAT</columnList>
                    <columnList xsi:type="xsd:string">LON</columnList>
                    <columnList xsi:type="xsd:string">PRICE_FROM</columnList>
                </columnList>
                <data soapenc:arrayType="xsd:anyType[][7]" xsi:type="soapenc:Array">
                    <data soapenc:arrayType="xsd:anyType[8]" xsi:type="soapenc:Array">
                        <data xsi:type="soapenc:int">488749</data>
                        <data xsi:type="soapenc:int">343675</data>
                        <data xsi:type="soapenc:int">1</data>
                        <data xsi:type="soapenc:int">1</data>
                        <data xsi:type="soapenc:string">landlords/photos/200702/1666542_P1010004.JPG</data>
                        <data xsi:type="soapenc:double">34.039126</data>
                        <data xsi:type="soapenc:double">-118.502758</data>
                        <data xsi:type="soapenc:double">2200.0</data>
                    </data>
                    <data soapenc:arrayType="xsd:anyType[8]" xsi:type="soapenc:Array">
                        <data xsi:type="soapenc:int">801593</data>
                        <data xsi:type="soapenc:int">573422</data>
                        <data xsi:type="soapenc:int">9</data>
                        <data xsi:type="soapenc:int">1</data>
                        <data xsi:type="soapenc:string" />
                        <data xsi:type="soapenc:double">34.105769</data>
                        <data xsi:type="soapenc:double">-118.322098</data>
                        <data xsi:type="soapenc:double">950.0</data>
                    </data>
                    <data soapenc:arrayType="xsd:anyType[8]" xsi:type="soapenc:Array">
                        <data xsi:type="soapenc:int">839587</data>
                        <data xsi:type="soapenc:int">606875</data>
                        <data xsi:type="soapenc:int">8</data>
                        <data xsi:type="soapenc:int">1</data>
                        <data xsi:type="soapenc:string">landlords/photos/201008/08022010145135_1821ShowingGuestHouse.JPG</data>
                        <data xsi:type="soapenc:double">34.104067</data>
                        <data xsi:type="soapenc:double">-118.313965</data>
                        <data xsi:type="soapenc:double">895.0</data>
                    </data>
                    <data soapenc:arrayType="xsd:anyType[8]" xsi:type="soapenc:Array">
                        <data xsi:type="soapenc:int">1111564</data>
                        <data xsi:type="soapenc:int">820568</data>
                        <data xsi:type="soapenc:int">12</data>
                        <data xsi:type="soapenc:int">19</data>
                        <data xsi:type="soapenc:string">landlords/photos/201311/3766660_11042013123040_342.JPG</data>
                        <data xsi:type="soapenc:double">33.990921</data>
                        <data xsi:type="soapenc:double">-118.4753626</data>
                        <data xsi:type="soapenc:double">1700.0</data>
                    </data>
                    <data soapenc:arrayType="xsd:anyType[8]" xsi:type="soapenc:Array">
                        <data xsi:type="soapenc:int">1135091</data>
                        <data xsi:type="soapenc:int">876166</data>
                        <data xsi:type="soapenc:int">9</data>
                        <data xsi:type="soapenc:int">1</data>
                        <data xsi:type="soapenc:string">landlords/photos/201409/09082014023258_163883043max.jpg</data>
                        <data xsi:type="soapenc:double">34.1006534</data>
                        <data xsi:type="soapenc:double">-118.317754</data>
                        <data xsi:type="soapenc:double">965.0</data>
                    </data>
                    <data soapenc:arrayType="xsd:anyType[8]" xsi:type="soapenc:Array">
                        <data xsi:type="soapenc:int">1148800</data>
                        <data xsi:type="soapenc:int">889148</data>
                        <data xsi:type="soapenc:int">8</data>
                        <data xsi:type="soapenc:int">1</data>
                        <data xsi:type="xsd:anyType" xsi:nil="true" />
                        <data xsi:type="soapenc:double">34.100468</data>
                        <data xsi:type="soapenc:double">-118.317696</data>
                        <data xsi:type="soapenc:double">965.0</data>
                    </data>
                    <data soapenc:arrayType="xsd:anyType[8]" xsi:type="soapenc:Array">
                        <data xsi:type="soapenc:int">1150099</data>
                        <data xsi:type="soapenc:int">890387</data>
                        <data xsi:type="soapenc:int">9</data>
                        <data xsi:type="soapenc:int">1</data>
                        <data xsi:type="soapenc:string">landlords/photos/200703/1699364_IMG_0167.JPG</data>
                        <data xsi:type="soapenc:double">34.1022861827</data>
                        <data xsi:type="soapenc:double">-118.310702368</data>
                        <data xsi:type="soapenc:double">950.0</data>
                    </data>
                </data>
            </getExcludedListingsReturn>
        </ns1:getExcludedListingsResponse>
    </soapenv:Body>
</soapenv:Envelope>
```