##Signup new member
http://www.westsiderentals.com/api/newMember.cfc?wsdl  
Here is the working example of signup page on desktop site: 
https://www.westsiderentals.com/secure/signup_fb.cfm

*Pass facebook user id as argument if you want to signup user with facebook login. Note that when u are passing fbuserid, DO NOT pass username/pass. On app, please hide username/pass fields as soon as user connects his fb account with WSR. 

```sh
"member_id" type="double"  // used for renewing a member later
"member_type_id" type="string"  //1 single, 6 dual, 901 gold
"fbuserid" type="string"  
"first_name" type="string"
"last_name" type="string"
"mem_email" type="string"
"mem_phone_a" type="string"
"mem_phone_b" type="string"
"mem_phone_c" type="string"
"member2_email" type="string"
"member2_firstname" type="string"
"member2_lastname" type="string"
"sender_first_name" type="string"  //for gifting
"sender_last_name" type="string"  //for gifting
"sender_email" type="string"  //for gifting
"sender_phone_a" type="string"  //for gifting
"sender_phone_b" type="string"  //for gifting
"sender_phone_c" type="string"  //for gifting
"sender_phone" type="string"  //for gifting
"credit_card_no" type="string"
"creditcard_type_id" type="string"  //1 american express, 2 visa, 3 mastercard, 4 discover
"credit_card_exp_mo" type="string"  //MMyyyy
"credit_card_cvs" type="string"  //3 or 4
"mem_street_number" type="string"  //can send default
"mem_street_address" type="string"  //can send default
"mem_city" type="string"  //can send default
"mem_state" type="string"  //can send default
"mem_zipcode" type="string"  //can send default
"username" type="string"
"password" type="string"
"member2_phone_a" type="string"
"member2_phone_b" type="string"
"member2_phone_c" type="string"
"contract_area" type="string"
"contract_structure" type="string"
"contract_bedrooms" type="string"
"contract_furnished" type="string"
"contract_maxrent" type="string"
"secretShake" type="string"
```
The Test Values 

http://www.westsiderentals.com/api/TESTsignupMember.cfm
```sh
"member_id" value="0"
"member_type_id" value="1"
"fbuserid" value="0"
"first_name" value="gregtest"
"last_name" value="lastname"
"mem_email" value="asdf@asd99999999.com"
"mem_phone_a" value="222"
"mem_phone_b" value="333"
"mem_phone_c" value="4444"
"member2_email" value="jo@jo.com"
"member2_firstname" value="jo"
"member2_lastname" value="go"
"sender_first_name" value=""
"sender_last_name" value=""
"sender_email" value=""
"sender_phone_a" value=""
"sender_phone_b" value=""
"sender_phone_c" value="" 
"sender_phone" value=""
"credit_card_no" value="xxxxxxxxxxxxxxxx"
"creditcard_type_id" value="1"
"credit_card_exp_mo" value="11"
"credit_card_exp_yr" value="17"
"credit_card_cvs" value="xxx"
"mem_street_number" value="1020"
"mem_street_address" value="wilshire blvd"
"mem_city" value="santa monica"
"mem_state" value="1"
"mem_zipcode" value="90401"
"username" value="asdf@42asd93f.com"
"password" value="test12345"
"member2_phone_a" value="123"
"member2_phone_b" value="456"
"member2_phone_c" value="4789"
"contract_area" value="1"
"contract_structure" value="4"
"contract_bedrooms" value="5"
"contract_furnished" value="1"
"contract_maxrent" value="500"	
"secretShake" value="secretShake"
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

