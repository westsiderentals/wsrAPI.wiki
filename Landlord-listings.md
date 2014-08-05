#Landlord Listings
## Get Landlord Listings [getListingsLandlord.cfc]
Get a landlord's listings
*  set the category you want to 1, the rest to zero
*  dotNet = false in ksoap api for android.
### getListingsLandlord method

+ Request for rented listings
```sh
currentOnly = 0;
"landlord_id" = 1432964;
 rented = 1;
scheduledOnly = 0;
secretShake = secretShake
```

+ Response 
```sh
 (
                {
            "AREA_ID" = 207;
            "AVAIL_DATE" = "2013-07-15T07:00:00.000Z";
            "AVAIL_DATE_TEXT" = "";
            "BATHROOM_TYPE_ID" = 1;
            "BEDROOM_TYPE_ID" = 1;
            DESCRIPTION = "Test Listing";
            FEATURED = false;
            "FURNISHED_TYPE_ID" = 1;
            ISWSRMANG = false;
            "KEY_OFFICE_ID" = 0;
            LAT = "34.0237856";
            "LISTING_ID" = 1056924;
            "LIST_DATE" = "2014-07-09T17:54:00.000Z";
            LON = "-118.4923399";
            "ORIG_PHOTO_URL" = "landlords/photos/201307/07152013141046_logo.jpg";
            "PRICE_FROM" = "500000.0";
            "PRICE_TO" = "";
            RANDNUM = "E77442E1-B5CC-4F1B-9042-AB651CC7773D";
            ROWNUM = 1;
            "STREET_NAME" = "Wilshire Boulevard";
            "STREET_NUMBER" = 1020;
            "STREET_TYPE_ID" = 1;
            ZIPCODE = 90401;
        },
)
```
