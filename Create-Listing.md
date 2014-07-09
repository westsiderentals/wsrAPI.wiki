#Create Listing
API: http://www.westsiderentals.com/api/createListing.cfc?wsdl
Method: createListing
#API Call Example
An example of using the API with the map search call (getMapLight.cfc).  Although most calls have the secret Shake as the last parameter, GetMap requires it to be put first.
In this section, the full XML request and response will be shown.  **Normally, the requests and responses will be shown without the xml tags**
###Parameters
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
	"area_id" =1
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
	"secretShake" ="Master08!"

```

