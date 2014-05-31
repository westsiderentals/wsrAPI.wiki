#Saved Searches
##Saved Searches [savedSearches.cfc]

### getSavedSearches method
Get a member's saved searches.

+ Request 
```sh
member_id = 123456
secretShake = secretShake
```

+ Response 
```sh
(
    {
        AREALIST = 62;
        "AREA_ID" = 0;
        BATHROOMS = 0;
        BEDROOMS = "1,6,3,16,4,7,17,5,2";
        FURNISHED = 0;
        KEYWORD = "";
        PETS = 0;
        PRICEHIGH = 2000;
        PRICELOW = 0;
        "PROPERTY_TYPE_ID" = 0;
        REGIONLIST = 0;
        "REGION_ID" = 0;
        REQLIST = "";
        SAVEDNAME = "1 bed beverly";
        "SEARCH_DATE" = "2014-05-06T16:33:00.000Z";
        "SEARCH_ID" = 28869740;
    }
)
```

### createSavedSearches method
Add a new saved search to a member
+ Parameter notes - pass 0 for any, closezips specifies mile radius
+ Request 
```sh
member_id = 4975181
area_id = 0
region_id = 0
arealist = 87,65
regionlist = 0
priceLow = 1000
priceHigh = 2000
property_type_id = 12
showshared = NO
showshort = NO
bedrooms = 4,17,3,5,16,1,6,7,2
bathrooms = 0
pets = 0
querysort = price_from
saved = 1
furnished = 0
reqlist = 
keyword = 
savedname = test
zipcode = 90230
closezips = 3  //mile radius
secretShake = secretShake
```

+ Response 
```sh
success
```

### deleteSavedSearches method
Deletes a saved search
+ Request 
```sh
member_id = 123456
search_id = 28827322
secretShake = secretShake
```

+ Response 
```sh
Search deleted successfully
```