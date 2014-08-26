#Listing Alerts
##Listing Alerts [listingAlerts.cfc]

### getListingAlerts method
Get a member's Listing Alert.

+ Request 
```sh
member_id = 123456
secretShake = secretShake
```

+ Response 
```sh
"PROFILE_AREALIST" = 62;
"PROFILE_BATHROOM" = "8,11,1,16,6,5,10,9,0,23,20,14,3,22,7,2,4,13,15,12";
"PROFILE_BEDROOM" = "3,6,1,16,4,7,2,17,5";
"PROFILE_FURNISHED" = "0,2,3";
"PROFILE_LEASE" = 0;
"PROFILE_PET" = 0;
"PROFILE_PRICEMAX" = 1800;
"PROFILE_PRICEMIN" = 0;
"PROFILE_PROPERTY" = "3,7,13,12,2";
"PROFILE_SHARED" = 0;
"PROFILE_SHORT" = 0;
"PROFILE_SHORT_MONTH" = 0;
"PROFILE_ZIPLIST" = "";
"WISHLIST_ALERT_TIME" = 9;
"WISHLIST_ALERT_TYPE" = 0;
"WISHLIST_DISABLE" = true;
"WISHLIST_STYLE" = instant;
```

### updateListingAlerts method
Update a member's listing alert
+ Request 
```sh
member_id = 123455
wishlist_disable = 1 //1 alerts off or 0 alerts on
wishlist_style = instant //digest or instant
wishlist_alert_type = 0 //0 both, 1 email, 2, text
wishlist_alert_time = 9 //2PM pass 14, 9AM pass 9
profile_property = 13,3,12,7,2
profile_lease = 0
profile_bedroom = 4,17,7,5,16,1,6,3,2
profile_bathroom = 12,20,15,11,2,23,22,8,7,10,6,9,0,13,5,3,16,1,14,4
profile_furnished = 0,2,3
profile_arealist = 62
profile_shared = 0
profile_short = 0
profile_short_month = 0
profile_pricemin = 0
profile_pricemax = 1800
profile_pet = 0
profile_ziplist = 
secretShake = secretShake
```

+ Response 
```sh
Listing Alerts updated successfully
```

##Non Member Alerts [setGuestEmail.cfc]
Set a listing alerts for non members
### setGuestEmail method
+ Secret Shake - Add as first parameter
+ Request 
```sh
email = Jdhdh@jdhdh.com
search_region = 1,5
search_structure = 13,12
search_bedrooms = 1
search_maxrent = 0
search_minrent = 500
mailinterval = 1,D //email daily “1,D”, email weekly “1,WW
cancel = 0
cellphone = 6161542212
secretShake = secretShake
```

+ Response 
```sh
"PROFILE_AREALIST" = 62;
Success
```