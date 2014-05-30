#Bedroom Types
##Parameters
* bedroom_type_id  
* listOrder - the order the site displays the option  
* name  
* visible - whether or not the site displays this option  
* count - bedroom count for the option  

##Search Parameter Guidelines
Bedrooms should be selected as "# bedrooms or more" instead of "# bedrooms".  
The *count* parameter is used to determine which bedrooms types to pass.  
###Count Above 0 Example
The user selects "4 bedrooms or more"  
the bedroom types with a count of 4 or more should be passed 
```sh
bedTypeList = 4,5,6,7
```  
###Count 0 Example  
: the user selects "Studio or more"  
The Studio type should be selected along with all the types with a count above 0.  
```sh
bedTypeList = 8, 1, 2, 3, 4, 5, 6, 7, 16, 17
```  

The exception is that the other bedroom types with a count of 0 (single/loft/bachelor/shared) should not be included

###Count Below 0 Example
For bedroom types with a negative count, do not include "or more"
The User selects "Shared Bedroom"  
All bedroom types with a negative count should be selected 
```sh
bedTypeList = 12,13
```  