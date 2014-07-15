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

