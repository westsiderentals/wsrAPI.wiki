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

#Send Messsages 
http://www.westsiderentals.com/api/sendMessage.cfc?wsdl

Testing the Message
http://www.westsiderentals.com/api/testSendMessage.cfm

```sh

<cfsetting requesttimeout="3600">

<cfinvoke method="sendMessage" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/sendMessage.cfc?wsdl" refreshwsdl="yes">
    <cfinvokeargument name="login_from" value="6133724">    
    <cfinvokeargument name="login_to" value="5702704">    
    <cfinvokeargument name="from_name" value="Test Landlord">    
    <cfinvokeargument name="to_name" value="Nasi Peretz">    
    <cfinvokeargument name="subject" value="Hello">    
    <cfinvokeargument name="body" value="Test Message">    
    <cfinvokeargument name="listing_id" value="6133724">    
    <cfinvokeargument name="secretShake" value="secretShake">        
</cfinvoke>
```


#Get Sent Messages
http://www.westsiderentals.com/api/getSentMessages.cfc?wsdl

Test Call for this API is
http://www.westsiderentals.com/api/testgetSentMessages.cfm
```sh

<cfsetting requesttimeout="3600">

<cfinvoke method="getSentMessages" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/getSentMessages.cfc?wsdl" refreshwsdl="yes">
    <cfinvokeargument name="login_id" value="6133724">    
    <cfinvokeargument name="secretShake" value="secretShake">
</cfinvoke>

```

```sh
 {
            BODY = "A member has submitted his/her application for rental of the listing at 1156 West 36th Place \n\n\t\t\t\tThe application can be downloaded here: |$((|a href=\"/rentapppdf.cfm?appid=222123\" target=\"_blank\"|))$|Member #4975181 Application|$((|/a|))$|\n\n\t\t\t\tNOTE: THIS APPLICATION IS UNSIGNED. IN ORDER TO RUN A CREDIT CHECK OR OTHER TENANT SCREENING SERVICES YOU MUST HAVE THE APPLICANT SIGN THE APPLICATION IN PERSON!!!\n\n\t\t\t\tALSO NOTE THAT BEFORE YOU CAN RECEIVE CREDIT CHECKS OR OTHER TENANT SCREENING SERVICES FROM WESTSIDE RENTALS YOU MUST BECOME REGISTERED AND COMPLIANT PURSUANT TO FEDERAL LAW AND CREDIT BUREAU REQUIREMENT. TO LEARN MORE ABOUT GETTING REGISTERED AND COMPLIANT PLEASE VISIT http://www.westsiderentals.com/tenantscreening.\n\n\t\t\t\t";
            "DATE_POSTED" = "2014-04-18T20:46:00.000Z";
            FORCEEMAILSUBJECT = "";
            "FROM_NAME" = "Greg Lee";
            ISAPP = 1;
            "LISTING_ID" = 1089176;
            "LOGIN_FROM" = 6202370;
            "LOGIN_TO" = 5891842;
            "MESSAGE_ID" = 2065783;
            RECEIVED = false;
            "REMOVE_RCVD" = false;
            "REMOVE_SENT" = false;
            SUBJECT = "Rental Application";
            "TO_NAME" = Landlord;
        },
```

#Delete Message 
http://www.westsiderentals.com/api/removeMessage.cfc?wsdl

Test Page to call the API
www.westsiderentals.com/api/testRemoveMessage.cfm

If you want other message IDs to test here are some more:
2123430
2123431
2123432
2123434
2123435
2123440

```sh
<cfsetting requesttimeout="3600">

<cfinvoke method="removeMessage" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/removeMessage.cfc?wsdl" refreshwsdl="yes">
    <cfinvokeargument name="login_id" value="6133724">    
    <cfinvokeargument name="message_id" value="6133724">
    <cfinvokeargument name="secretShake" value="secretShake">
</cfinvoke>
```

#Mark Message Read
http://www.westsiderentals.com/api/markAsRead.cfc?wsdl

+method: markAsRead
+ Request
```sh
message_id = "123456"
secretShake = secretShake
```

Test Page to call the API
www.westsiderentals.com/api/testMarkAsRead.cfm

```sh
<cfsetting requesttimeout="3600">

<cfinvoke method="markAsRead" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/markAsRead.cfc?wsdl" refreshwsdl="yes">
    <cfinvokeargument name="message_id" value="2151864">
    <cfinvokeargument name="secretShake" value="Master08!">
</cfinvoke>

<h1>Raw Data</h1>

<cfdump var="#rawXMLoutput#">
```