#Listing Actions
###Mark Listing Available
API: http://www.westsiderentals.com/api/markAvailable.cfc?wsdl  
Method: markAvailable  

•Does NOT put the listing into the available/live category, instead marks the listing as still available so wsr doesn't have to call the landlord about the status of the listing

+ request
```sh
"listing_id" =1375714
"secretShake" ="secretshake"
```

+ response
```sh
Success
```  

###Mark Listing Rented
API: http://www.westsiderentals.com/api/markRented.cfc?wsdl  
Method: markRented

+ request
```sh
"listing_id" =1375714
"secretShake" ="secretshake"
```

+ response
```sh
Success
```

###Mark Listing Deleted
API: http://www.westsiderentals.com/api/markDeleted.cfc?wsdl  
Method: markDeleted

+ request
```sh
"listing_id" =1375714
"secretShake" ="secretshake"
```

+ response
```sh
Success
```

###Mark Listing Live
API: http://www.westsiderentals.com/api/markLive.cfc?wsdl  
Method: markLive

+ request
```sh
"listing_id" =1375714
"secretShake" ="secretshake"
```

+ response
```sh
Success
```  

###Mark Listing Saved
API: http://www.westsiderentals.com/api/markSaved.cfc?wsdl  
Method: markSaved

+ request
```sh
"listing_id" =1375714
"secretShake" ="secretshake"
```

+ response
```sh
Success
```  