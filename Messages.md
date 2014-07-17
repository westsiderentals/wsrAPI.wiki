#Messages
API: http://www.westsiderentals.com/api/getInbox.cfc?wsdl

Method: getInbox
###Parameters
* loginID is from getLogin/getMember
+ request
```sh
"login_id" = 6133724;
"secretShake = secretshake"
```

+ response
```sh
 (
                {
            BODY = "A member has submitted his/her application for rental of the listing at 1020 Wilshire Blvd \n\nThe application can be downloaded here: |$((|a href=\"/rentapppdf.cfm?appid=215010\" target=\"_blank\"|))$|Member #4583270 Application|$((|/a|))$|\n\nNOTE: THIS APPLICATION IS UNSIGNED. IN ORDER TO RUN A CREDIT CHECK OR OTHER TENANT SCREENING SERVICES YOU MUST HAVE THE APPLICANT SIGN THE APPLICATION IN PERSON!!!\n\nALSO NOTE THAT BEFORE YOU CAN RECEIVE CREDIT CHECKS OR OTHER TENANT SCREENING SERVICES FROM WESTSIDE RENTALS YOU MUST BECOME REGISTERED AND COMPLIANT PURSUANT TO FEDERAL LAW AND CREDIT BUREAU REQUIREMENT. TO LEARN MORE ABOUT GETTING REGISTERED AND COMPLIANT PLEASE VISIT http://www.westsiderentals.com/tenantscreening.\n\n";
            "DATE_POSTED" = "2013-10-05T16:58:00.000Z";
            FORCEEMAILSUBJECT = "";
            "FROM_NAME" = "Nasi Peretz";
            ISAPP = 1;
            "LISTING_ID" = 1014590;
            "LOGIN_FROM" = 5702704;
            "LOGIN_TO" = 6133724;
            "MESSAGE_ID" = 1984984;
            RECEIVED = true;
            "REMOVE_RCVD" = false;
            "REMOVE_SENT" = false;
            SUBJECT = "Rental Application";
            "TO_NAME" = Landlord;
        },
)
```
