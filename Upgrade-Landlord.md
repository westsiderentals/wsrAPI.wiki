## landlordUpgrade.cfc
***
#### request :shipit:
```xml
<cfinvoke method="landlordUpgrade" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/landlordUpgrade.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="landlord_id" value="1375714">
	
	<!--- 1153: $50 | 1145: $60 | 1158: $70  --->
	<cfinvokeargument name="member_type_id" value="1145">

	<cfinvokeargument name="first_name" value="William">
	<cfinvokeargument name="last_name" value="Tester">
	<cfinvokeargument name="member2_firstname" value="">
	<cfinvokeargument name="member2_lastname" value="">
	<cfinvokeargument name="credit_card_name" value="William Tester">
	
	<!--- 1: Amex | 2: Visa | 3: MC | 4: Discover  --->
	<cfinvokeargument name="creditcard_type_id" value="2">
	
	<cfinvokeargument name="credit_card_no" value="4111111111">
	<cfinvokeargument name="credit_card_zip" value="90230">
	<cfinvokeargument name="credit_card_exp_mo" value="06">
	<cfinvokeargument name="credit_card_exp_yr" value="2015">
	<cfinvokeargument name="credit_card_cvs" value="123">
	<cfinvokeargument name="secretShake" value="Master08!">
</cfinvoke>
```