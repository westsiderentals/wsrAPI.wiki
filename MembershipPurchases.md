#Membership Purchases
##Upgrade Membership [setUpgradeMembership.cfc]
Upgrade a regular member to a Gold or Dual membership 
### upgradeMembership method
+ Secret Shake - Add as first parameter
+ Request 
```sh
secretShake = secretShake
credit_card_no = 111530115431111
credit_card_name = Test Name
credit_card_exp_mo = 01
credit_card_exp_yr = 2014
credit_card_cvs = 1111
credit_card_zip = 90401
member_id = 4975181
chargeamount = 1
member2_firstname = 
member2_lastname = 
member2_phone = 
member2_email = 
member_type_id = 6
```

+ Response 
```sh
Credit Card Failed
```

##Extend Membership [setExtendMembership.cfc]
Extend the member's service
### extendMembership method
+ Test page - http://awsdev.westsiderentals.com/api/testExtendMembership.cfm
+ Secret Shake - Add as first parameter
+ Request 
```sh
secretShake = secretShake
credit_card_no = 111530115431111
credit_card_name = Test Name
credit_card_exp_mo = 01
credit_card_exp_yr = 2014
credit_card_cvs = 1111
credit_card_zip = 90401
member_id = 4975181
chargeamount = 1
member2_firstname = Greg
member2_lastname = Lee
member2_phone = (310) 576-1451
member2_email = extsgnsrblu@gmail.com
member_type_id = 901
ext_id = 3
extendFrom = expire //extend from expiration date
```

+ Response 
```sh
success - Card Declined
```