#Photos

###Upload photo URL To WSR DB
*http://www.westsiderentals.com/api/uploadPhoto.cfc?wsdl  
method - uploadPhoto
+ request
```sh
listing_id
photoUrl = http://static.westsiderentals.com/photos/landlords/photos/201407/07182014224133_236HalfSpalding107.jpg%22%3E
photoOrder
isPrimary
secretShake
```

###Upload multiple photo URLs To WSR DB
*http://www.westsiderentals.com/api/uploadMultiplePhotos.cfc?wsdl  
method - uploadMultiplePhotos
+ request
```sh
listing_id
photoUrls = "http://static.westsiderentals.com/photos/landlords/photos/201407/07182014224133_236HalfSpalding107.jpg,http://static.westsiderentals.com/photos/landlords/photos/201408/08172014130423_IMG8413.JPG"
secretShake
```

## Listing Photos [getPhotos.cfc]
Get the photo urls for a listing
### getPhotos method 
+ bug - returns wrong base url, switch "www.westsiderentals.com/" with "static.westsiderentals.com/"
+ Request 
```sh
listing_id =233445
secretShake = secretShake
```

+ Response
```sh
(
    {
    FILEPATH = "http://www.westsiderentals.com/photos/landlords/photos/201004/04032010105130_014.JPG";
    }
)
```

## Listing Large Photos [getLargePhotos.cfc]
Get the photo urls for a listing
### getLargePhotos method 
+ bug - returns wrong base url, switch "www.westsiderentals.com/" with "static.westsiderentals.com/"
+ Request 
```sh
listing_id =233445
secretShake = secretShake
```

+ Response
```sh
(
    {
    FILEPATH = "http://www.westsiderentals.com/photos/landlords/photos/600/201004/04032010105130_014.JPG";
    }
)
```