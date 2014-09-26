#Search Listings
search listing related methods

##Search Parameter Guidelines
Bedrooms and Bathrooms should be selected as "# bedrooms or more" instead of "# bedrooms".  
The *count* parameter is used to determine which bedrooms/bathrooms types to pass.  
###Count Above 0 Example
The user selects "4 bedrooms or more"  
the bedroom types with a count of 4 or more should be passed 
```sh
bedTypeList = 4,5,6,7
```  
###Count 0 Example  
: the user selects "Studio or more"  
The Studio type should be selected along with all the types with a count above 0.  
```sh
bedTypeList = 8, 1, 2, 3, 4, 5, 6, 7, 16, 17
```  

The exception is that the other bedroom types with a count of 0 (single/loft/bachelor/shared) should not be included

###Count Below 0 Example
For bedroom types with a negative count, do not include "or more"
The User selects "Shared Bedroom"  
All bedroom types with a negative count should be selected 
```sh
bedTypeList = 12,13
```  

###Member Price Options
The allowed price range for searching is $0(any)-$30,000  
The prices should increment by 100's until $15k, where it should increment by 500's until 30k
```sh
0,100,200,300..14900,15000,15500,16000..30000
```  
###Guest Price Options
The allowed price range for searching is $0(any)-$30,000  
The prices should increment by 500's until $30k
```sh
0,500,1000,1500....30000
```  

###Member Area/Region Options
A logged in member should be able to select multiple areas

###Guest Area/Region Options
Guest users should only be able to select single regions for searching, not areas

## MapSearch [getMapLight.cfc]
Get partial listing data for a map area

### getMap method
+ SecretShake - put as first parameter
+ Parameters Notes
    + coordinates - coordinates of polygon to search
    + 0 for any
+ Request 
```sh
secretShake = secretShake
coordinates = POLYGON((-118.526809 33.974509,-118.457109 33.974509,-118.457109 34.073436,-118.526809 34.073436,-118.526809 33.974509))
priceLow = 1000
priceHigh = 2000
leaseTypeList = 0
propTypeList = 12
bedTypeList = 4,17,3,5,16,1,6,7,2
bathTypeList = 0
petsList = 0
furnList = 0
```

+ Response 
```sh
 (
    {
    "BATHROOM_TYPE_ID" = 1;
    "BEDROOM_TYPE_ID" = 8;
    LAT = "34.0204492164";
    "LISTING_ID" = 25767;
    LON = "-118.486535472";
    "ORIG_PHOTO_URL" = "landlords/photos/201003/03112010170010_1517.bmp";
    "PRICE_FROM" = "1275.0";
    "PROPERTY_ID" = 68260;
    }
)
```

## Area Search [getAreaSearchLight.cfc]
Get partial listing datat for selected areas

### getAreaSearchLight method
+ SecretShake - put as first parameter
+ Parameters notes
    * 0 for any
+ Request 
```sh
secretShake = secretShake
areaIds = 87,65
priceLow = 1000
priceHigh = 2000
propTypeList = 12
leaseTypeList = 0
bedTypeList = 4,17,3,5,16,1,6,7,2
bathTypeList = 0
petsList = 0
furnList = 0
```

+ Response 
```sh
(
    {
        "BATHROOM_TYPE_ID" = 1;
        "BEDROOM_TYPE_ID" = 1;
        LAT = "33.996964";
        "LISTING_ID" = 1114743;
        LON = "-118.422757";
        "ORIG_PHOTO_URL" = "";
        "PRICE_FROM" = "1050.0";
    }
)
```
##map search with excluding
http://www.westsiderentals.com/api/getMapLightFull.cfc?wsdl  
2.http://www.westsiderentals.com/api/testMapLight.cfm

```sh
<cfsetting requesttimeout="3600">

<cfinvoke method="getMap" returnvariable="rawXMLoutput1" webservice="http://www.westsiderentals.com/api/getMapLightFull.cfc?wsdl" refreshwsdl="yes">


	<cfinvokeargument name="coordinates" value="POLYGON((-118.50726943463086 34.04272889248153,-118.47637005150318 34.04272889248153,-118.47637005150318 34.00580875697798,-118.50726943463086 34.00580875697798,-118.50726943463086 34.04272889248153))">
	<cfinvokeargument name="priceLow" value="500">
	<cfinvokeargument name="priceHigh" value="1000">
	<cfinvokeargument name="leaseTypeList" value="0">
	<cfinvokeargument name="propTypeList" value="0">
	<cfinvokeargument name="bedTypeList" value="0">
	<cfinvokeargument name="bathTypeList" value="0">
	<cfinvokeargument name="petsList" value="0">
	<cfinvokeargument name="furnList" value="0">
	<cfinvokeargument name="memberID" value="6133724">
	<cfinvokeargument name="secretShake" value="secretShake">
</cfinvoke>

<h1>Raw Data</h1>

<cfdump var="#rawXMLoutput1#">
```
##area Search with excluding
http://www.westsiderentals.com/api/getAreaSearchLightFull.cfc?wsdl  
http://www.westsiderentals.com/api/testgetAreaSearchLight.cfm 

```sh

<cfinvoke method="getAreaSearchLight" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/getAreaSearchLightFull.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="secretShake" value="secretShake">
	<cfinvokeargument name="areaIds" value="65,87">
	<cfinvokeargument name="priceLow" value="0">
	<cfinvokeargument name="priceHigh" value="3000">
	<cfinvokeargument name="propTypeList" value="12">
	<cfinvokeargument name="leaseTypeList" value="0">
	<cfinvokeargument name="bedTypeList" value="4,6,7,16,5,3,2,17">
	<cfinvokeargument name="bathTypeList" value="0">
	<cfinvokeargument name="petsList" value="0">
	<cfinvokeargument name="furnList" value="0">
	<cfinvokeargument name="memberID" value="6133724">
</cfinvoke>

<h1>Raw Data</h1>

<cfdump var="#rawXMLoutput#">
```

##Full Member area search with amenities and pagination
reqList is the argument where u want to pass the list of our amenities separated by comma. 
http://www.westsiderentals.com/api/getMemberAreaSearch.cfc?wsdl
Test page: 
http://www.westsiderentals.com/api/testGetMemberAreaSearch.cfm

```sh
<cfinvoke method="getMemberAreaSearch" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/getMemberAreaSearch.cfc?wsdl" refreshwsdl="yes">
<cfinvokeargument name="secretShake" value="secretshake">
<cfinvokeargument name="areaIds" value="65,87">
<cfinvokeargument name="priceLow" value="0">
<cfinvokeargument name="priceHigh" value="3000">
<cfinvokeargument name="propTypeList" value="12">
<cfinvokeargument name="leaseTypeList" value="0">
<cfinvokeargument name="bedTypeList" value="4,6,7,16,5,3,2,17">
<cfinvokeargument name="bathTypeList" value="0">
<cfinvokeargument name="petsList" value="0">
<cfinvokeargument name="furnList" value="0">
<cfinvokeargument name="reqList" value="">
<cfinvokeargument name="memberID" value="6133724">
<cfinvokeargument name="pageNum" value="1">
<cfinvokeargument name="pageSize" value="20">
<cfinvokeargument name="sortOrder" value="list_date DESC"> (list_date/price_from DESC/ASC)
</cfinvoke>

<h1>Raw Data</h1>
```

Possible amenities options (reqList) are: 
##Amenity Options
Param Name | name
-----------|-------
accessible	 | Wheelchair Accessible
elevator	 | Elevator
balcony	 | Balcony
fireplace	 | Fireplace
hookups	 | Washer/Dryer Hookups
laundry	 | Laundry on Site
wdinunit	 | Laundry in Unit
pool	 | Pool
aircond	 | Air Conditioning
central_air	 | Central Air
central_heat	 | Central Heat
hardwood	 | Hardwood Floors
dishwasher	 | Dishwasher
refrigerator	 | Refrigerator
microwave	 | Microwave
parking	 | Parking Included
spa	 | Spa/Jacuzzi
patio	 | Patio
stove	 | Stove
yard	 | Yard
garage	 | Garage

```sh
accessible,
elevator,
balcony,
fireplace,
hookups,
laundry,
wdinunit,
pool,
aircond,
central_air,
central_heat,
hardwood,
dishwasher,
refrigerator,
microwave,
parking,
spa,
patio,
stove,
yard,
garage
```		

*response
```sh
<RESULTS> 
	<TOTALRECORDS>28</TOTALRECORDS>
	<LISTINGS> 
		<LISTING> 
			<BATHROOM_TYPE_ID>22</BATHROOM_TYPE_ID>
			<BEDROOM_TYPE_ID>2</BEDROOM_TYPE_ID> 
			<LAT>34.058865</LAT> 
			<LON>-118.468418</LON> 
			<LIST_DATE>2014-09-04 11:58:00.0</LIST_DATE>
			<LISTING_ID>1134404</LISTING_ID>
			<ORIG_PHOTO_URL>landlords/photos/201409/09042014115932_000.JPG</ORIG_PHOTO_URL> 
			<PRICE_FROM>2975</PRICE_FROM> 
		</LISTING> 
	</LISTINGS> 
</RESULTS>
```	

•empty response
```sh
<error> No Records </error>
```					   

