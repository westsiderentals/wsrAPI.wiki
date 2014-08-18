#Create Listing
API: http://www.westsiderentals.com/api/createListing.cfc?wsdl  

Method: createListing
+ for current live listings, only give them the option to "editOnly" and "postLater"
+ priceTo is used to specify rent payment recurrence aka daily, weekly or monthly.

###Parameters
+ params with types  

```sh
"landlord_id" type="double"
"listing_id" type="double"
"action" type="string"
"street_number" type="string"
"street_name" type="string"
"property_type_id" type="double"
"total_units" type="string"
"zipcode" type="string"
"lat" type="double"
"lon" type="double"
"area_id" type="double"
"use_alt_address" type="double"
"alt_address" type="string"
"contact_name" type="string"
"contact_phone" type="string"
"contact_alt_phone" type="string"
"contact_fax" type="string"
"contact_email" type="string"
"pool" type="double"
"laundry" type="double"
"quiet_nhood" type="double"
"description" type="string"
"listing_type_id" type="double"
"lease_type_id" type="double"
"bedroom_type_id" type="double"
"bathroom_type_id" type="double"
"unit_type_id" type="double"
"flooring_type_id" type="double"
"furnished_type_id" type="double"
"pet_type_id" type="double"
"parking_type_id" type="double"
"parking_qty" type="double"
"price_from" type="double"
"price_to" type="string"
"open_house" type="string"
"squareFootage" type="string"
"schoolDistrict" type="string"
"unit_no" type="string"
"dontshowunitno" type="double"
"deposit" type="string"
"patio" type="double"
"elevator" type="double"
"controlled_access" type="double"
"central_air" type="double"
"central_heat" type="double"
"stove" type="double"
"microwave" type="double"
"yard" type="double"
"dishwasher" type="double"
"wd" type="double"
"refrigerator" type="double"
"accessible" type="double"
"fireplace" type="double"
"air_conditioner" type="double"
"wd_hookups" type="double"
"spa" type="string"
"balcony" type="double"
"otheramenities" type="string"
"utilities" type="double"
"gardener" type="double"
"cable" type="double"
"utils_partial" type="double"
"water" type="double"
"gas" type="double"
"electricity" type="double"
"trash" type="double"
"pool_service" type="double"
"hot_water" type="double"
"association_fees" type="double"
"maid_service" type="double"
"exclusive" type="double"
"list_date" type="string"
"availdate" type="string"
"signrequest" type="double"
"request_sign_notes" type="string"
"secretShake" type="string"
```  

+ request
```sh
"landlord_id" =1375714
"listing_id" =0
"action" ="postNow" <!--- Possible s:  postNow / dontPost / postLater / editOnly ---
"street_number" ="5555"
"street_name" ="Hogan Dr"
"property_type_id" =1		
"total_units" ="12"
"zipcode" ="91381"		
"lat" ="34.3892"
"lon" ="118.5883"
"area_id" =1  (unused, must be set to 1)
"use_alt_address" =0
"alt_address" =""
"contact_name" ="William Tiu"
"contact_phone" ="323-555-4455"
"contact_alt_phone" =""		
"contact_fax" =""
"contact_email" ="xyz@yahoo.com"
"pool" =1
"laundry" =1
"quiet_nhood" =1
"description" ="Nice apartment in good school district"
"listing_type_id" =1
"lease_type_id" =1
"bedroom_type_id" =1
"bathroom_type_id" =1
"unit_type_id" =1
"flooring_type_id" =1
"furnished_type_id" =1
"pet_type_id" =1
"parking_type_id" =1
"parking_qty" =2
"price_from" =1200
"price_to" =""
"open_house" ="no open house"
"squareFootage" ="1200 sqft"
"schoolDistrict" ="william h heart schools"
"unit_no" ="111"
"dontshowunitno" =0
"deposit" ="$1200"
"patio" =0
"elevator" =0
"controlled_access" =0
"central_air" =1
"central_heat" =1
"stove" =1
"microwave" =1
"yard" =0
"dishwasher" =1
"wd" =0
"refrigerator" =1
"accessible" =0
"fireplace" =1
"air_conditioner" =0
"wd_hookups" =1
"spa" =0
"balcony" =1
"otheramenities" ="water trash included!"
"utilities" =1
"gardener" =1
"cable" =0
"utils_partial" =0
"water" =1
"gas" =0
"electricity" =0
"trash" =1
"pool_service" =0
"hot_water" =1
"association_fees" =0
"maid_service" =0
"exclusive" =1	
"list_date" ="12/30/2013"
"availdate" ="01/10/2014"
"signrequest" =1
"request_sign_notes" ="Place sign outside my door"	
"secretShake" ="secretshake"

```

+ response
```sh
"LISTING_ID" = 1125091
"PROPERTY_ID" = 866506
```


