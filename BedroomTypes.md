#Bedroom Types
##Parameters
* bedroom_type_id  
* listOrder - the order the site displays the option  
* name  
* visible - whether or not the site displays this option  
* count - bedroom count for the option  

##Search Parameter Guidelines
Bedrooms and Bathrooms should be selected as "# bedrooms or more" instead of "# bedrooms".  
The *count* parameter is used to determine which bedrooms/bathrooms types to pass.  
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

##Types
bedroom_type_id | listOrder | name | visible | count
----------------|-----------|------|---------|------
0 | 0 | Any | TRUE | 0
1 | 5 | 1 bedroom | TRUE | 1
2 | 6 | 2 bedrooms | TRUE | 2
3 | 7 | 3 bedrooms | TRUE | 3
4 | 8 | 4 bedrooms | TRUE | 4
5 | 9 | 5 bedrooms | FALSE | 5
6 | 10 | 6 bedrooms | FALSE | 6
7 | 11 | 7 bedrooms | FALSE | 7
8 | 4 | Studio | TRUE | 0
9 | 3 | Single | FALSE | 0
10 | 2 | Loft | FALSE | 0
11 | 1 | Bachelor | FALSE | 0
12 | 1 | Private Bedroom | FALSE | -1
13 | 1 | Shared Bedroom | TRUE | -2
14 | 14 | Other Bedroom Option | FALSE | 0
15 | 15 | Bedroom N/A | FALSE | 0
16 | 12 | 8 bedrooms | FALSE | 8
17 | 13 | 9 bedrooms | FALSE | 9

