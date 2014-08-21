##Signup new member
http://www.westsiderentals.com/api/newMember.cfc?wsdl

```sh
		<cfargument name="member_id" type="numeric" required="yes">
		<cfargument name="member_type_id" type="string" required="yes">
		<cfargument name="first_name" type="string" required="yes">
		<cfargument name="last_name" type="string" required="yes">
		<cfargument name="mem_email" type="string" required="yes">
		<cfargument name="mem_phone_a" type="string" required="yes">
		<cfargument name="mem_phone_b" type="string" required="yes">
		<cfargument name="mem_phone_c" type="string" required="yes">
		<cfargument name="member2_email" type="string" required="yes">
		<cfargument name="sender_first_name" type="string" required="yes">
		<cfargument name="sender_last_name" type="string" required="yes">
		<cfargument name="sender_email" type="string" required="yes">
		<cfargument name="sender_phone_a" type="string" required="yes">
		<cfargument name="sender_phone_b" type="string" required="yes">
		<cfargument name="sender_phone_c" type="string" required="yes"> 
		<cfargument name="sender_phone" type="string" required="yes">
		<cfargument name="credit_card_no" type="string" required="yes">
		<cfargument name="creditcard_type_id" type="string" required="yes">
		<cfargument name="credit_card_exp_mo" type="string" required="yes">
		<cfargument name="credit_card_cvs" type="string" required="yes">
		<cfargument name="mem_street_number" type="string" required="yes">
		<cfargument name="mem_street_address" type="string" required="yes">
		<cfargument name="mem_city" type="string" required="yes">
		<cfargument name="mem_state" type="string" required="yes">
		<cfargument name="mem_zipcode" type="string" required="yes">
		<cfargument name="username" type="string" required="yes">
		<cfargument name="password" type="string" required="yes">
		<cfargument name="member2_phone_a" type="string" required="yes">
		<cfargument name="member2_phone_b" type="string" required="yes">
		<cfargument name="member2_phone_c" type="string" required="yes">
		<cfargument name="contract_area" type="string" required="yes">
		<cfargument name="contract_structure" type="string" required="yes">
		<cfargument name="contract_bedrooms" type="string" required="yes">
		<cfargument name="contract_furnished" type="string" required="yes">
		<cfargument name="contract_maxrent" type="string" required="yes">
		<cfargument name="secretShake" type="string" required="yes">
```
The Test page is 

http://www.westsiderentals.com/api/TESTsignupMember.cfm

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
* username exists already
```sh
<success>
TRUE
</success>
```

* username doesn't exist
```sh
<success>
FALSE
</success>
```

