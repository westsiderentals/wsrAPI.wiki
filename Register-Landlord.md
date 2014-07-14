#Register Landlord
API: http://www.westsiderentals.com/api/registerLandlord.cfc?wsdl

Method: registerLandlord
###Parameters
+ request
```sh
,@"username" value="test123">
,@"password" value="123456">
,@"landlord_type_id" value=1> (numeric value)
,@"first_name" value="alice">
,@"last_name" value="tiu">
,@"company_name" value="xyz Inc">	
,@"ll_street_number" value="1156">
,@"ll_street_address" value="w 36th pl">
,@"ll_unit" value="111">
,@"ll_city" value="Culver City">
,@"ll_state" value=7> (numeric value)
,@"ll_zipcode" value="90230">
,@"ll_phone" value="(323) 444-8585">
,@"ll_phone_ext" value="1234">		
,@"ll_fax" value="(323) 333-4545">
,@"ll_email" value="xyz@yahoo.com">
,@"website" value="http://www.xyz.com">
,@"secretShake" value="secretshake">
```

+ response
```sh
"LISTING_ID" = 1125091
"PROPERTY_ID" = 866506
```

