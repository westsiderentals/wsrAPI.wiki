#RentalApplication
##Apply to Listing [applyToListing.cfc]
Apply to a listing
### processApplyToListing method
+ Request 
```sh
member_id = 111111
listing_id = 1089176
current_address = Jahshshhsbsnndndbbd
current_city = Jdhdh
current_state = Skdfjdkfjk
current_zip = 4646466
current_salary = Ksidkdjdie
ssn = 6464646466
dob = 05/13/2014 (errors out if not a real date )
dual_application = no
member2_current_address = 
member2_current_city = 
member2_current_state = 
member2_current_zip = 
member2_current_salary = 
member2_ssn = 
member2_dob = 
creditcard_type_id = 2
credit_card_name = 
credit_card_no = 
credit_card_zip = 
credit_card_exp_mo = 01
credit_card_exp_yr = 2014
secretShake = secretShake
```

+ Response 
```sh
APPID223376
```

##Rental Application [getRentalApplication.cfc]
The member's info that is passed to the landlord when you apply to a listing
### getRentalApplication method
Get the member's rental application
+ Request 
```sh
member_id = 4975181
secretShake = secretShake
```

+ Response 
```sh
"ALL_OCCUPANTS" = "";
BIRTHDATE = "1900-01-01T08:00:00.000Z"; * web service returns "true" if birthdate is empty
CONVICTED = false;
"CONVICTED_EXP" = skdfjdkfjkj;
"CREDIT_PROBLEMS" = true;
"CREDIT_PROBLEMS_EXP" = laksdjfkjasdlkf;
"CURREMP_ADDRESS" = starbucks;
"CURREMP_COMPANY" = wsr;
"CURREMP_OCCUPATION" = "mobile developer";
"CURREMP_PHONE" = 2345;
"CURREMP_SALARY" = Kdjfjfh;
"CURRENT_ADDRESS" = asdfdsf;
"CURRENT_CITY" = Santa;
"CURRENT_HOWLONG" = "Really long";
"CURRENT_MGRPHONE" = "";
"CURRENT_RENT" = xcxc;
"CURRENT_STATE" = CA;
"CURRENT_ZIP" = 5;
EVICTED = false;
"EVICTED_EXP" = sdkfjkdjf;
"FIRST_NAME" = Greg;
ID = 92688;
ISPRIMARY = true;
"LAST_NAME" = Lee;
"MEMBER2_BIRTHDATE" = "04/21/2006";
"MEMBER2_CURREMP_SALARY" = Jahshshhsbsnndndbbd;
"MEMBER2_CURRENT_ADDRESS" = Jdhdh;
"MEMBER2_CURRENT_CITY" = "";
"MEMBER2_CURRENT_STATE" = "";
"MEMBER2_CURRENT_ZIP" = "";
"MEMBER2_FIRSTNAME" = Greg;
"MEMBER2_LASTNAME" = Lee;
"MEMBER2_SSN" = 823774;
"MEMBER_ID" = 4975181;
"MEM_PHONE" = "(310) 576-1451";
PETS = false;
"PETS_EXP" = skdfjkasdjfk;
"PREVEMP_ADDRESS" = "";
"PREVEMP_COMPANY" = "";
"PREVEMP_OCCUPATION" = "";
"PREVEMP_PHONE" = "";
"PREVEMP_SALARY" = "";
"PRIOR_ADDRESS" = "680 SIERRA MADRE BLVD";
"PRIOR_CITY" = "San Marino";
"PRIOR_HOWLONG" = "";
"PRIOR_MGRPHONE" = "";
"PRIOR_RENT" = "";
"PRIOR_STATE" = "CA - California";
"PRIOR_ZIP" = 911081436;
"REF1_ADDRESS" = "";
"REF1_NAME" = "";
"REF1_PHONE" = "";
"REF1_RELATION" = "";
"REF1_TIME" = "";
"REF2_ADDRESS" = "";
"REF2_NAME" = "";
"REF2_PHONE" = "";
"REF2_RELATION" = "";
"REF2_TIME" = "";
SSN = 4455;
"VEHICLE1_COLOR" = "";
"VEHICLE1_LIC" = "";
"VEHICLE1_MAKE" = "";
"VEHICLE1_MODEL" = "";
"VEHICLE1_STATE" = "";
"VEHICLE1_YEAR" = "";
"VEHICLE2_COLOR" = "";
"VEHICLE2_LIC" = "";
"VEHICLE2_MAKE" = "";
"VEHICLE2_MODEL" = "";
"VEHICLE2_STATE" = "";
"VEHICLE2_YEAR" = "";
```

##Edit Application [editRentalApplication.cfc]
Edit the member's rental application
### editRentalApplication method
+ Request 
```sh
member_id = 4975181
isprimary = 1
CURRENT_ADDRESS = asdfdsf
CURRENT_CITY = Santa
CURRENT_STATE = CA
CURRENT_ZIP = 5
CURRENT_HOWLONG = Really long
CURRENT_RENT = xcxc
CURRENT_MGRPHONE = 
PRIOR_ADDRESS = 680 SIERRA MADRE BLVD
PRIOR_CITY = San Marino
PRIOR_STATE = CA - California
PRIOR_ZIP = 911081436
PRIOR_HOWLONG = 
PRIOR_RENT = 
PRIOR_MGRPHONE = 
CURREMP_COMPANY = wsr
CURREMP_OCCUPATION = mobile developer
CURREMP_SALARY = Kdjfjfh
CURREMP_ADDRESS = starbucks
CURREMP_PHONE = 2345
PREVEMP_COMPANY = 
PREVEMP_OCCUPATION = 
PREVEMP_SALARY = 
PREVEMP_ADDRESS = 
PREVEMP_PHONE = 
REF1_NAME = 
REF1_ADDRESS = 
REF1_RELATION = 
REF1_PHONE = 
REF1_TIME = 
REF2_NAME = 
REF2_ADDRESS = 
REF2_RELATION = 
REF2_PHONE = 
REF2_TIME = 
VEHICLE1_MAKE = 
VEHICLE1_MODEL = 
VEHICLE1_YEAR = 
VEHICLE1_COLOR = 
VEHICLE1_LIC = 
VEHICLE1_STATE = 
VEHICLE2_MAKE = 
VEHICLE2_MODEL = 
VEHICLE2_YEAR = 
VEHICLE2_COLOR = 
VEHICLE2_LIC = 
VEHICLE2_STATE = 
ALL_OCCUPANTS = 
CREDIT_PROBLEMS = 1
CREDIT_PROBLEMS_EXP = laksdjfkjasdlkf
PETS = 0
PETS_EXP = skdfjkasdjfk
EVICTED = 0
EVICTED_EXP = sdkfjkdjf
CONVICTED = 0
CONVICTED_EXP = skdfjdkfjkj
secretShake = secretShake
```

+ Response 
```sh
rental application updated success
```