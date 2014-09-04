##Signup new member
method - signup
http://www.westsiderentals.com/api/newMember.cfc?wsdl  
Here is the working example of signup page on desktop site: 
https://www.westsiderentals.com/secure/signup_fb.cfm

*Pass facebook user id as argument if you want to signup user with facebook login. Note that when u are passing fbuserid, DO NOT pass username/pass. On app, please hide username/pass fields as soon as user connects his fb account with WSR. 

```sh
"member_id" value="0"   // used for renewing a member later
"member_type_id" value="1"
"fbuserid" value="0"
"first_name" value="gregtest" (REQUIRED)
"last_name" value="lastname" (REQUIRED)
"mem_email" value="asdf@asd99999999.com"  (REQUIRED)
"mem_phone_a" value="222" (REQUIRED)
"mem_phone_b" value="333" (REQUIRED)
"mem_phone_c" value="4444" (REQUIRED)
"member2_email" value="jo@jo.com"
"member2_firstname" value="jo"
"member2_lastname" value="go"
"sender_first_name" value="" //gifting
"sender_last_name" value="" //gifting
"sender_email" value=""  //gifting
"sender_phone_a" value=""  //gifting
"sender_phone_b" value="" //gifting
"sender_phone_c" value="" //gifting
"sender_phone" value=""  //gitfting
"credit_card_no" value="xxxxxxxxxxxxxxxx" (REQUIRED)
"creditcard_type_id" value="1" (REQUIRED)
"credit_card_exp_mo" value="11" (REQUIRED)
"credit_card_exp_yr" value="17" (REQUIRED)
"credit_card_cvs" value="xxx" (REQUIRED)
"mem_street_number" value="1020" (REQUIRED)
"mem_street_address" value="wilshire blvd" (REQUIRED)
"mem_city" value="santa monica" (REQUIRED)
"mem_state" value="1" (REQUIRED)
"mem_zipcode" value="90401" (REQUIRED)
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
The Test Values 

http://www.westsiderentals.com/api/TESTsignupMember.cfm  

##error responses
https://github.com/gregjlee/wsrAPI/wiki/Error-Responses  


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

