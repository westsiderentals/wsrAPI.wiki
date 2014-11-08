###creditCheckApply Request
+ <b>API:</b> http://www.westsiderentals.com/api/creditCheckApply.cfc?wsdl
+ <b>Test Page:</b> http://www.westsiderentals.com/api/testCreditCheckApply.cfm
```xml
<cfinvoke method="creditCheckApply" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/creditCheckApply.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="landlord_id" value="1395778">
	<cfinvokeargument name="listing_id" value="1128278">
	<cfinvokeargument name="login_id" value="5702704">
	<cfinvokeargument name="ll_name" value="Nasi Peretz">
	<cfinvokeargument name="ll_phone" value="8058909609">
	<cfinvokeargument name="ll_email" value="nasi@westsiderentals.com">
	<cfinvokeargument name="ll_fax" value="8058909610">
	<cfinvokeargument name="product_type" value="3">
	<cfinvokeargument name="credit_card_no" value="371530115437003">
	<cfinvokeargument name="credit_card_name" value="Mark Verge">	
	<cfinvokeargument name="credit_card_exp_mo" value="11">
	<cfinvokeargument name="credit_card_exp_yr" value="17">
	<cfinvokeargument name="credit_card_cvs" value="9166">
	<cfinvokeargument name="credit_card_zip" value="90401">
	<cfinvokeargument name="chargeamount" value="1">	
	<cfinvokeargument name="secretShake" value="Master08!">
</cfinvoke>
```
###creditCheckApply Response

+ Full XML response  
```xml
API gives 500 error so no clue right now
```
