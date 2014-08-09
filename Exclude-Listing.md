#Favorites/Clipboard
The clipboard was recently renamed to favorites.  Favorites are listings saved by users.  
## Get Favorites [getClipboardLight.cfc]
Get member's favorite listings.  This returns partial listing data.

### getClipboard method

+ Request 
```sh
member_id = 123456
sortBy = PRICE_FROM
secretShake = secretShake
```

+ Response 
```sh
(
    {
        "bathroom_type_id" = 18;
        "bedroom_type_id" = 12;
        lat = "34.009619";
        "listing_id" = 880790;
        lon = "-118.480694";
        photo = "http://www.westsiderentals.com/photos/landlords/photos/201102/02212011003108_cortyard.jpg";
        "price_from" = "900.0";
    }
)
```

## Add Favorite [setClipboard.cfc]
Add a listing to a member's favorites

### setClipboard method

+ Request 
```sh
Completed this new API to Exclude listings
http://www.westsiderentals.com/api/excludeListing.cfc?wsdl

Sample Page
http://www.westsiderentals.com/api/testExcludeListing.cfm

Test content on the page
<cfsetting requesttimeout="3600">

<cfinvoke method="excludeListing" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/excludeListing.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="listing_id" value="6133724">	
	<cfinvokeargument name="member_id" value="6133724">
	<cfinvokeargument name="secretShake" value="Master08!">
</cfinvoke>
```

+ Response 
```sh
success
```

## Remove Favorite [removeClipboard.cfc]
Remove a listing to a member's favorites

### removeClipboard method

+ Request 
```sh
member_id = 123456
listing_id = 1112783
secretShake = secretShake
```

+ Response 
```sh
success
```