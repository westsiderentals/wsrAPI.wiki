#Feedback  
http://www.westsiderentals.com/api/setFeedback.cfc?wsdl
send feedback

+ Full Request Feedback
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <setFeedback>
         <secretShake>secretShake</secretShake>
         <improved>List View</improved>
         <favorite>Listing Details, Saved Searches</favorite>
         <otherSuggestions>yara yara</otherSuggestions>
         <improvedSuggestion />
         <favoriteSuggestion>,</favoriteSuggestion>
      </setFeedback>
   </soap:Body>
</soap:Envelope>
```

+ Response 
```sh
success
```

#New feature requests  
http://www.westsiderentals.com/api/setFeature.cfc?wsdl  
send new feature requests

+ Full Request new feature requests
```sh
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns="http://api" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <soap:Body>
      <setFeature>
         <secretShake>secretShake</secretShake>
         <feature>Pay my rent</feature>
         <featureSuggestion />
         <featureComment />
      </setFeature>
   </soap:Body>
</soap:Envelope>
```

+ Response 
```sh
success
```