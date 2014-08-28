#Price Compare

API: http://www.westsiderentals.com/api/priceCompare.cfc?wsdl  
Method: priceCompare  

+ request
```sh
"listing_id" =1375714
"secretShake" ="secretshake"
```

+ response
```sh
<success> 
    <NumberofListings>16</NumberofListings>
    <PriceRange>$1,050.00 - $2,350.00</PriceRange>
    <MeanPrice>$1,688.94</MeanPrice>
    <MedianPrice>$1,795.00</MedianPrice>
    <SuggestedPrice>$1,700.00 - $2,100.00</SuggestedPrice>
</success>
```  									