#Member
## Login Member [getLogin.cfc]
Get member info with username and password.  MemberTypeID of 0 is a Landlord.

### getLogin method

+ Request 
```sh
username = testuser
password = testpassword
secretShake = secretShake
```

+ Response for Regular Member
```sh
address = "1020 Wilshire blvd";
city = "Santa Monica";
"corp_id" = 0;
email = "useremail@gmail.com";
"employee_id" = 0;
expiration = "2014-07-29 10:20:00.0";
firstname = Greg;
grouplist = "Basic Member,Profile Member";
"landlord_id" = 0;
"landlord_type_id" = 0;
lastname = Lee;
"login_id" = 620234;
"member_id" = 234345;
"member_type_id" = 901;
phone = "(310) 576-1451";
startday = "2013-07-15 12:32:00.0";
username = testuser;
zip = 90401;
```

+ Response for Landlord
```sh
address = "1020 Wilshire blvd";
city = "Santa Monica";
"corp_id" = 0;
email = "useremail@gmail.com";
"employee_id" = 0;
expiration = "";
firstname = Greg;
grouplist = "Basic Landlord,Profile Landlord,Media Admin Landlord";
"landlord_id" = 1444453;
"landlord_type_id" = 1;
lastname = Lee;
"login_id" = 620234;
"member_id" = 0;
"member_type_id" = 0;
phone = "(310) 576-1451";
startday = "";
username = testuser;
zip = 90401;

```

## Get Member [getMember.cfc]
Get member info with memberID.  MemberTypeID of 0 is a Landlord.

### getMember method

+ Request 
```sh
member_id = 123456
secretShake = secretShake
```

+ Response for Regular Member
```sh
address = "1020 Wilshire blvd";
city = "Santa Monica";
"corp_id" = 0;
email = "useremail@gmail.com";
"employee_id" = 0;
expiration = "2014-07-29 10:20:00.0";
firstname = Greg;
grouplist = "Basic Member,Profile Member";
"landlord_id" = 0;
"landlord_type_id" = 0;
lastname = Lee;
"login_id" = 620234;
"member_id" = 234345;
"member_type_id" = 901;
phone = "(310) 576-1451";
startday = "2013-07-15 12:32:00.0";
username = testuser;
zip = 90401;
```

+ Response for Landlord
```sh
address = "1020 Wilshire blvd";
city = "Santa Monica";
"corp_id" = 0;
email = "useremail@gmail.com";
"employee_id" = 0;
expiration = "";
firstname = Greg;
grouplist = "Basic Landlord,Profile Landlord,Media Admin Landlord";
"landlord_id" = 1444453;
"landlord_type_id" = 1;
lastname = Lee;
"login_id" = 620234;
"member_id" = 0;
"member_type_id" = 0;
phone = "(310) 576-1451";
startday = "";
username = testuser;
zip = 90401;

```

##getFacebook
Here is the facebook Login API.  Let me know if you guys have any questions.

API:
http://www.westsiderentals.com/api/getFacebookLogin.cfc?wsdl

Method: 
getFacebookLogin

Parameters:
```sh
<cfinvoke method="getFacebookLogin" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/getFacebookLogin.cfc?wsdl" refreshwsdl="yes">
   <cfinvokeargument name="fbuserid" value="777406745655826">   
   <cfinvokeargument name="secretShake" value="Master08!">
</cfinvoke>
```