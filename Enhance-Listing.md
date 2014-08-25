#Enhance Listing
BaseURL: http://www.westsiderentals.com/api/  
**Secret Shake - Add as the last parameter unless noted**

 <cfinvoke method="enhanceListing" returnvariable="rawXMLoutput1" webservice="http://www.westsiderentals.com/api/enhanceListing.cfc?wsdl" refreshwsdl="yes">
     <cfinvokeargument name="cardexpmonth" value="09">
     <cfinvokeargument name="cardexpyear" value="2017">
     <cfinvokeargument name="zip" value="91307">
     <cfinvokeargument name="cvv" value="580">
     <cfinvokeargument name="cardnumber" value="4111111111111111">
     <cfinvokeargument name="listing_id" value="413213">
     <cfinvokeargument name="cardname" value="Nasi Peretz">
     <cfinvokeargument name="typeOfFeaturedRental" value="1">    
     <cfinvokeargument name="secretShake" value="Master08!">    
 </cfinvoke>
