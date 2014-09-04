##Signup new member
method - signup
http://www.westsiderentals.com/api/newMember.cfc?wsdl  
Here is the working example of signup page on desktop site: 
https://www.westsiderentals.com/secure/signup_fb.cfm

*Pass facebook user id as argument if you want to signup user with facebook login. Note that when u are passing fbuserid, DO NOT pass username/pass. On app, please hide username/pass fields as soon as user connects his fb account with WSR. 

```sh
    "member_id = 0",
    "member_type_id = 1",
    "fbuserid = 0",
    "first_name = gregtest",
    "last_name = lastname",
    "mem_email = asd@asd.com",
    "mem_phone_a = 222",
    "mem_phone_b = 333",
    "mem_phone_c = 4444",
    "member2_email = ",
    "member2_firstname = ",
    "member2_lastname = ",
    "sender_first_name = ",
    "sender_last_name = ",
    "sender_email = ",
    "sender_phone_a = ",
    "sender_phone_b = ",
    "sender_phone_c = ",
    "sender_phone = ",
    "credit_card_no = xxxxxxxxxxxxxxx",
    "creditcard_type_id = 1",
    "credit_card_exp_mo = 11",
    "credit_card_exp_yr = 17",
    "credit_card_cvs = 9166",
    "mem_street_number = 1020",
    "mem_street_address = wilshire blvd",
    "mem_city = santa monica",
    "mem_state = 1",
    "mem_zipcode = 90401",
    "username = gregtest13",
    "password = gregtest",
    "member2_phone_a = ",
    "member2_phone_b = ",
    "member2_phone_c = ",
    "contract_area = 1",
    "contract_structure = 4",
    "contract_bedrooms = 5",
    "contract_furnished = 1",
    "contract_maxrent = 500"
    "secretShake = secret"
```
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

