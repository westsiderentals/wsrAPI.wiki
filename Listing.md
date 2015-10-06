#Listing 
Listing-related resources of *WSR API*.

## Get Listing [getListing.cfc]
Get the full listing data

### getListing method

+ Parameter Notes
    + listing_id - listing identifier
+ Request
```sh
listing_id = 123456
secretShake = secretShake
```
+ Response
```sh
ACCESSIBLE = false;
"AIR_CONDITIONER" = false;
"ALT_ADDRESS" = "10st near Montana";
"APP_FEE_REQUIRED" = false;
"AREA_ID" = 207;
"AREA_NAME" = "Santa Monica";
"ASSOCIATION_FEES" = false;
"AVAIL_DATE" = "2014-06-03T07:00:00.000Z";
"AVAIL_DATE_TEXT" = "";
BALCONY = false;
"BATHROOM_TYPE_ID" = 1;
"BEDROOM_TYPE_ID" = 1;
CABLE = false;
CALENDAR = "";
CALENDARTYPE = "";
"CC_PROP_VERIFIED" = 1209526;
"CENTRAL_AIR" = false;
"CENTRAL_HEAT" = true;
"CONFIRMED_BY" = "Landlord on web";
"CONTACT_ALT_PHONE" = "";
"CONTACT_ALT_PHONE_EXT" = "";
"CONTACT_EMAIL" = "";
"CONTACT_FAX" = "";
"CONTACT_NAME" = nancy;
"CONTACT_PHONE" = "(424) 245-6950";
"CONTACT_PHONE_EXT" = "";
"CONTROLLED_ACCESS" = false;
"CREDIT_CHECK_COMPLIANCE" = true;
"DATE_CONFIRMED" = "2014-05-07T04:18:00.000Z";
"DATE_FEATEXP" = "";
DEPOSIT = 2500;
DESCRIPTION = "upper N of Wilshire Prime Santa Monica hardwood floor Bright";
DISHWASHER = true;
DONTSHOWUNITNO = true;
ELECTRICITY = false;
ELEVATOR = false;
EXCLUSIVE = false;
FEATURED = false;
FIREPLACE = false;
"FLOORING_TYPE_ID" = 3;
"FURNISHED_TYPE_ID" = 1;
GARDENER = true;
GAS = false;
HASADVANCEDFLOORPLAN = "";
HASFLOORPLAN = false;
HASPHOTO = true;
HASVIDEO = false;
HASVIRTTOUR = false;
"HOT_WATER" = true;
ISPHOTOPLUS = false;
ISWSRMANG = false;
"KEY_COUNT" = 0;
"KEY_OFFICE_ID" = 0;
"LANDLORD_ID" = 1209526;
"LANDLORD_TYPE_ID" = 1;
"LAST_PRICE_REDUCE" = "1900-01-01T08:00:00.000Z";
LAT = "34.02835";
LAUNDRY = true;
"LEASE_TYPE_ID" = 1;
"LISTING_ID" = 820333;
"LISTING_TYPE_ID" = 2;
"LIST_DATE" = "2014-05-02T15:26:00.000Z";
LON = "-118.49677";
"MAID_SERVICE" = false;
MICROWAVE = false;
"OPEN_HOUSE" = "";
"ORIG_PHOTO_URL" = "landlords/photos/201005/05162010140613_apt5eatingareaWinCE.jpg";
OTHERAMENITIES = "Bright and sunny, nice quiet bldg, 1 block to Montana shopping, entertainment & fine dining, close to the beach, Hardwood floor, stove,dish washer walk-in mirror closet, smooth ceiling with recess lighting.\n\n\nRent Control fee $28";
"PARKING_QTY" = 1;
"PARKING_TYPE_ID" = 1;
PATIO = false;
"PET_TYPE_ID" = 1;
POOL = false;
"POOL_ON_SITE" = "";
"POOL_SERVICE" = false;
"PRICE_FROM" = "1875.0";
"PRICE_TO" = "";
"PROPERTY_ID" = 589746;
"PROPERTY_TYPE_ID" = 12;
"QUIET_NHOOD" = true;
REFRIGERATOR = false;
"REGION_ID" = 1;
REMOVED = false;
RENTED = false;
REPLACED = 0;
SPECIALOPENHOUSE = "";
SQUAREFOOTAGE = "aprox 750";
STOVE = true;
"STREET_NAME" = "Idaho Ave";
"STREET_NUMBER" = 1025;
"STREET_TYPE_ID" = 1;
"TOTAL_UNITS" = 11;
TRASH = true;
"UNIT_NO" = "";
"UNIT_TYPE_ID" = 3;
"USE_ALT_ADDRESS" = true;
UTILITIES = false;
"UTILS_PARTIAL" = false;
"VT_URL" = "";
WATER = true;
WD = false;
"WD_HOOKUPS" = false;
YARD = false;
ZIPCODE = 90403;
```

## get listingID with textID --- deprecated
```sh
WSDL
http://www.westsiderentals.com/api/getListingID.cfc?Wsdl

Sample
http://www.westsiderentals.com/api/testTextID.cfm

<cfsetting requesttimeout="3600">

<cfinvoke method="getListingID" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/getListingID.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="text_id" value="k4635">
	<cfinvokeargument name="secretShake" value="secretShake">
</cfinvoke>
```  

## Check Landlord App [checkLandlordApp.cfc]
Check if a landlord wants to take online rental application or not
### checkLandlordApp method
+ false(NO) - the landlord doesn't mind online rental app
+ true(YES) - the landlord mind online rental app
```sh
listing_id =233445
secretShake = secretShake
```

## Listing Photos [getPhotos.cfc]
Get the photo urls for a listing
### getPhotos method 
+ bug - returns wrong base url, switch "www.westsiderentals.com/" with "static.westsiderentals.com/"
+ Request 
```sh
listing_id =233445
secretShake = secretShake
```

+ Response
```sh
(
    {
    FILEPATH = "http://www.westsiderentals.com/photos/landlords/photos/201004/04032010105130_014.JPG";
    }
)
```

## Listing Large Photos [getLargePhotos.cfc]
Get the larger /600 photo urls if they're available, if not it returns the regular sized url
### getLargePhotos method 
+ Request 
```sh
listing_id =233445
secretShake = secretShake
```

+ Response
```sh
<photos>				
	<photoUrl>http://static.westsiderentals.com/photos/landlords/photos/201408/600/08062014154909_27Out.9andoutside013edited.JPG</photoUrl>
	<photoUrl>http://static.westsiderentals.com/photos/landlords/photos/201408/600/08062014154936_27Out.9andoutside004edited.JPG</photoUrl>
</photos>
```

## Register member's viewed listings [setViewing.cfc]
+ Request 
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <setViewing>
         <listing_id>12345</listing_id>
         <member_id>98765</member_id>
        <secretShake>secretShake</secretShake>
      </setViewing>
   </soap:Body>
</soap:Envelope>
```