###getCompliance Request
+ http://www.westsiderentals.com/api/getCompliance.cfc?wsdl
```xml
<cfinvoke method="getComliance" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/getCompliance.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="landlord_id" value="1131450">
	<cfinvokeargument name="landlordName" value="William Noa">
	<cfinvokeargument name="phone" value="3233339087">
	<cfinvokeargument name="alternatePhone" value="1131450">
	<cfinvokeargument name="address" value="1156 W 36th pl">
	<cfinvokeargument name="city" value="Los Angeles">
	<cfinvokeargument name="State" value="CA">
	<cfinvokeargument name="zip" value="90007">
	<cfinvokeargument name="email" value="xyz@yahoo.com">
	<cfinvokeargument name="fax" value="3237860987">
	<cfinvokeargument name="ssn" value="6623339876">
	<cfinvokeargument name="units" value="2">
	<cfinvokeargument name="businessName" value="some rental company">
	<cfinvokeargument name="contactPerson" value="William Noa">
	<cfinvokeargument name="businessTitle" value="1131450">
	<cfinvokeargument name="businessPhone" value="3334445555">
	<cfinvokeargument name="web" value="http://www.xys.com">
	<cfinvokeargument name="year" value="1233">
	<cfinvokeargument name="secretShake" value="Master08!">
</cfinvoke>
```
###getCompliance Response

+ Full XML response  
```xml
This bad boy surrounded by that soapxml crap.
{"regID":"5998"}
```


###uploadComplianceDocs Request
+ http://www.westsiderentals.com/api/uploadComplianceDocs.cfc?wsdl
```xml
<cfinvoke method="uploadComplianceDocs" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/uploadComplianceDocs.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="regID" value="123">
	<cfinvokeargument name="license" value="xyz.pdf">
	<cfinvokeargument name="rentalCopy" value="xyz.pdf">
	<cfinvokeargument name="taxReturn" value="xyz.pdf">
	<cfinvokeargument name="phoneBill" value="xyz.pdf">
	<cfinvokeargument name="propertyProof" value="xyz.pdf">
	<cfinvokeargument name="property" value="xyz.pdf">
	<cfinvokeargument name="propertyTax" value="xyz.pdf">
	<cfinvokeargument name="secretShake" value="Master08!">
</cfinvoke>
```
###uploadComplianceDocs Response

+ Full XML response  
```xml
Don't know the response yet, but I will soon.
```

###checkCompliance Request

+ <b>API:</b> http://www.westsiderentals.com/api/checkCompliance.cfc?wsdl
+ <b>Test Page:</b> http://www.westsiderentals.com/api/checkCompliance.cfm
```xml
<cfinvoke method="checkCompliance" returnvariable="rawXMLoutput" webservice="http://www.westsiderentals.com/api/checkCompliance.cfc?wsdl" refreshwsdl="yes">
	<cfinvokeargument name="secretShake" value="Master08!">
	<cfinvokeargument name="landlordID" value="2">
</cfinvoke>
```

###checkCompliance Response

+ Not Compliant
```xml
<success> <description>Landlord is NOT COMPLIANT</description> </success>
```

+ Compliant
```xml
<success> <description>Landlord is COMPLIANT</description> </success>
```