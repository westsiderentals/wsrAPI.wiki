#Search Listings
search listing related methods
## Bedroom/Bathroom Parameter Guidelines
The bedroom and bathroom parameters should be selected as "# or more bedrooms" not just "# bedrooms".  This is to maximize the results.  see [Bedroom Guidelines] for details  
[Bedroom Guidelines]:https://github.com/gregjlee/wsrAPI/wiki/BedroomType#search-parameter-guidelines

## MapSearch [getMapLight.cfc]
Get partial listing data for a map area

### getMap method
+ SecretShake - put as first parameter
+ Parameters Notes
    + coordinates - coordinates of polygon to search
    + 0 for any
+ Request 
```sh
coordinates = POLYGON((-118.526809 33.974509,-118.457109 33.974509,-118.457109 34.073436,-118.526809 34.073436,-118.526809 33.974509))
priceLow = 1000
priceHigh = 2000
leaseTypeList = 0
propTypeList = 12
bedTypeList = 4,17,3,5,16,1,6,7,2
bathTypeList = 0
petsList = 0
furnList = 0
```

+ Response 
```sh
 (
    {
    "BATHROOM_TYPE_ID" = 1;
    "BEDROOM_TYPE_ID" = 8;
    LAT = "34.0204492164";
    "LISTING_ID" = 25767;
    LON = "-118.486535472";
    "ORIG_PHOTO_URL" = "landlords/photos/201003/03112010170010_1517.bmp";
    "PRICE_FROM" = "1275.0";
    "PROPERTY_ID" = 68260;
    }
)
```

## Area Search [getAreaSearchLight.cfc]
Get partial listing datat for selected areas

### getAreaSearchLight method
+ SecretShake - put as first parameter
+ Parameters notes
    * 0 for any
+ Request 
```sh
areaIds = 87,65
priceLow = 1000
priceHigh = 2000
propTypeList = 12
leaseTypeList = 0
bedTypeList = 4,17,3,5,16,1,6,7,2
bathTypeList = 0
petsList = 0
furnList = 0
```

+ Response 
```sh
(
    {
        "BATHROOM_TYPE_ID" = 1;
        "BEDROOM_TYPE_ID" = 1;
        LAT = "33.996964";
        "LISTING_ID" = 1114743;
        LON = "-118.422757";
        "ORIG_PHOTO_URL" = "";
        "PRICE_FROM" = "1050.0";
    }
)
```
