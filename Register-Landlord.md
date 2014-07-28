#Register Landlord
API: http://www.westsiderentals.com/api/registerLandlord.cfc?wsdl

Method: registerLandlord
###Parameters
+ request
```sh
"username = demouser1",
"password = demouser1",
"landlord_type_id = 1", (number)
"first_name = Greg",
"last_name = Lee",
"company_name = ",
"ll_street_number = 680",
"ll_street_address = fleet st",
"ll_unit = ",
"ll_city = gotham",
"ll_state = 7",   (number)
"ll_zipcode = 90401",
"ll_phone = (626)921-6136",
"ll_phone_ext = ",
"ll_fax = ",
"ll_email = wsr@gmail.com",
"website = ",
"secretShake = secretshake"
```

+ response
* get landlord_id
```sh
 
{
"ACCOUNT_EXECUTIVE" = "";
ACTIVE = true;
"APP_FEE_REQUIRED" = false;
"BILLING_ADDRESS" = "";
"BILLING_CITY" = "";
"BILLING_STATE_ID" = "";
"BILLING_ZIPCODE" = "";
"CC_ACCOUNT_TYPE" = "";
"CC_COMPANY_NAME" = "";
"CC_CONTACT_ADDRESS" = "";
"CC_CONTACT_EMAIL" = "";
"CC_CONTACT_FAX" = "";
"CC_CONTACT_NAME" = "";
"CC_CONTACT_PHONE" = "";
"CC_CONTACT_PHONE_EXT" = "";
"CC_FED_TAX_ID" = "";
"CC_INSPECTION_APPROVED" = false;
"CC_NOTES" = "";
"CC_PRIMARY_FNAME" = "";
"CC_PRIMARY_LNAME" = "";
"CC_PRIMARY_SSN" = "";
"CC_SECONDARY_FNAME" = "";
"CC_SECONDARY_LNAME" = "";
"CC_SECONDARY_SSN" = "";
"COMPANY_NAME" = "";
"COMPLIANCE_DATE" = "";
CONFIRMATIONIDS = "";
CONFIRMED = 1;
CONTACTPHONE = "";
"COURTESY_CALL_BY" = "";
"COURTESY_CALL_DATE" = "";
"COURTESY_CALL_STATUS" = 0;
"CREATED_BY" = "Landlord on web";
"CREDITCARD_CVS" = "";
"CREDITCARD_EXP" = "";
"CREDITCARD_NAME" = "";
"CREDITCARD_NO" = "";
"CREDITCARD_TYPE_ID" = "";
"CREDIT_CHECK" = false;
"CREDIT_CHECK_COMPLIANCE" = false;
"CREDIT_CHECK_LEADDATE" = "";
"DATE_CREATED" = "2014-07-15T00:42:00.000Z";
"DATE_FEATLEAD" = "";
"DATE_LAST_MODIFIED" = "2014-07-15T00:42:00.000Z";
DISABLED = false;
DNC = false;
"DNC_REASON" = "";
DNE = false;
"DNE_REASON" = "";
DNF = false;
"DNF_REASON" = "";
DNT = true;
FEATLEADEMPLOYEE = "";
FEATLEADSENT = false;
FEATURESCHECKNO = "";
FILEPATHNAME = "";
"FIRST_NAME" = Greg;
FLDTIMESTAMP = "AAAAAGzkHcA=";
"FROM_WEB" = true;
"ID_VERIFIED" = false;
INVOICE = false;
"INVOICE_ATTN" = "";
"INVOICE_DATE" = "";
"LANDLORD_ID" = 1449731;
"LANDLORD_TYPE_ID" = 1;
"LAST_MODIFIED_BY" = "Landlord on web";
"LAST_NAME" = Lee;
"LL_ALT_PHONE" = "";
"LL_ALT_PHONE_EXT" = "";
"LL_CITY" = gotham;
"LL_EMAIL" = "wsr@gmail.com";
"LL_FAX" = "";
"LL_PHONE" = "(626)921-6136";
"LL_PHONE_EXT" = "";
"LL_STATE" = 7;
"LL_STREET_ADDRESS" = "fleet st";
"LL_STREET_NUMBER" = 680;
"LL_STREET_TYPE_ID" = 1;
"LL_UNIT" = "";
"LL_ZIPCODE" = 90401;
"LOGIN_ID" = 6293924;
"MESSAGE_OK" = true;
"NON_COMPLIANCE_REASONS" = "";
NOONLINEAPP = false;
NOPHOTOREQUEST = "";
NOSIGNREQUEST = false;
NOTES = "";
"PACKET_RECEIVED_DATE" = "";
"PACKET_SEND_DATE" = "2014-07-15T00:42:00.000Z";
"PACKET_SENT_BY" = "";
PASS = demouser1;
PAYMENTTYPEFEATURES = "";
"PM_BROKERAGE" = false;
"PM_BROKERAGE_LEADDATE" = "";
"PREFERRED_CONTACT_METHOD_ID" = 1;
"PROMO_EMAIL_DATE" = "";
"SEC_ACCOUNT_EXECUTIVE" = "";
"SEE_NOTES" = "";
SENDWELCOME = false;
STOPBUGGING = true;
"TMP_LL_EMAIL_HIDDEN" = "";
"TMP_LL_FAX_HIDDEN" = "";
"TMP_PASSWORD" = "";
"TMP_USERNAME" = "";
"TO_DO_TASK" = "";
"TO_DO_TASK_DATE" = "";
UNITSOWNED = "";
USERNAME = demouser1;
VIOLATING = "";
WEBSITE = "";
}
```


#Check if username is taken
API: http://www.westsiderentals.com/api/checkUsername.cfc?wsdl


Method: checkUsername
###Parameters
+ request
```sh
"username = demouser1",
"secretShake = secretshake"
```

+ response
* get landlord_id
```sh
 
{
"ACCOUNT_EXECUTIVE" = "";
ACTIVE = true;
"APP_FEE_REQUIRED" = false;
"BILLING_ADDRESS" = "";
"BILLING_CITY" = "";
"BILLING_STATE_ID" = "";
"BILLING_ZIPCODE" = "";
"CC_ACCOUNT_TYPE" = "";
"CC_COMPANY_NAME" = "";
"CC_CONTACT_ADDRESS" = "";
"CC_CONTACT_EMAIL" = "";
"CC_CONTACT_FAX" = "";
"CC_CONTACT_NAME" = "";
"CC_CONTACT_PHONE" = "";
"CC_CONTACT_PHONE_EXT" = "";
"CC_FED_TAX_ID" = "";
"CC_INSPECTION_APPROVED" = false;
"CC_NOTES" = "";
"CC_PRIMARY_FNAME" = "";
"CC_PRIMARY_LNAME" = "";
"CC_PRIMARY_SSN" = "";
"CC_SECONDARY_FNAME" = "";
"CC_SECONDARY_LNAME" = "";
"CC_SECONDARY_SSN" = "";
"COMPANY_NAME" = "";
"COMPLIANCE_DATE" = "";
CONFIRMATIONIDS = "";
CONFIRMED = 1;
CONTACTPHONE = "";
"COURTESY_CALL_BY" = "";
"COURTESY_CALL_DATE" = "";
"COURTESY_CALL_STATUS" = 0;
"CREATED_BY" = "Landlord on web";
"CREDITCARD_CVS" = "";
"CREDITCARD_EXP" = "";
"CREDITCARD_NAME" = "";
"CREDITCARD_NO" = "";
"CREDITCARD_TYPE_ID" = "";
"CREDIT_CHECK" = false;
"CREDIT_CHECK_COMPLIANCE" = false;
"CREDIT_CHECK_LEADDATE" = "";
"DATE_CREATED" = "2014-07-15T00:42:00.000Z";
"DATE_FEATLEAD" = "";
"DATE_LAST_MODIFIED" = "2014-07-15T00:42:00.000Z";
DISABLED = false;
DNC = false;
"DNC_REASON" = "";
DNE = false;
"DNE_REASON" = "";
DNF = false;
"DNF_REASON" = "";
DNT = true;
FEATLEADEMPLOYEE = "";
FEATLEADSENT = false;
FEATURESCHECKNO = "";
FILEPATHNAME = "";
"FIRST_NAME" = Greg;
FLDTIMESTAMP = "AAAAAGzkHcA=";
"FROM_WEB" = true;
"ID_VERIFIED" = false;
INVOICE = false;
"INVOICE_ATTN" = "";
"INVOICE_DATE" = "";
"LANDLORD_ID" = 1449731;
"LANDLORD_TYPE_ID" = 1;
"LAST_MODIFIED_BY" = "Landlord on web";
"LAST_NAME" = Lee;
"LL_ALT_PHONE" = "";
"LL_ALT_PHONE_EXT" = "";
"LL_CITY" = gotham;
"LL_EMAIL" = "wsr@gmail.com";
"LL_FAX" = "";
"LL_PHONE" = "(626)921-6136";
"LL_PHONE_EXT" = "";
"LL_STATE" = 7;
"LL_STREET_ADDRESS" = "fleet st";
"LL_STREET_NUMBER" = 680;
"LL_STREET_TYPE_ID" = 1;
"LL_UNIT" = "";
"LL_ZIPCODE" = 90401;
"LOGIN_ID" = 6293924;
"MESSAGE_OK" = true;
"NON_COMPLIANCE_REASONS" = "";
NOONLINEAPP = false;
NOPHOTOREQUEST = "";
NOSIGNREQUEST = false;
NOTES = "";
"PACKET_RECEIVED_DATE" = "";
"PACKET_SEND_DATE" = "2014-07-15T00:42:00.000Z";
"PACKET_SENT_BY" = "";
PASS = demouser1;
PAYMENTTYPEFEATURES = "";
"PM_BROKERAGE" = false;
"PM_BROKERAGE_LEADDATE" = "";
"PREFERRED_CONTACT_METHOD_ID" = 1;
"PROMO_EMAIL_DATE" = "";
"SEC_ACCOUNT_EXECUTIVE" = "";
"SEE_NOTES" = "";
SENDWELCOME = false;
STOPBUGGING = true;
"TMP_LL_EMAIL_HIDDEN" = "";
"TMP_LL_FAX_HIDDEN" = "";
"TMP_PASSWORD" = "";
"TMP_USERNAME" = "";
"TO_DO_TASK" = "";
"TO_DO_TASK_DATE" = "";
UNITSOWNED = "";
USERNAME = demouser1;
VIOLATING = "";
WEBSITE = "";
}
```


