#State Types
##Parameters
* bathroom_type_id  
* listOrder - the order the site displays the option  
* name  
* visible - whether or not the site displays this option  
* count - bathroom count for the option  

##Types
```sh
[
  {
    "optionID":3,
    "name":"AL"
  },
  {
    "optionID":2,
    "name":"AK"
  },
  {
    "optionID":1,
    "name":"AB"
  },
  {
    "optionID":5,
    "name":"AZ"
  },
  {
    "optionID":4,
    "name":"AR"
  },
  {
    "optionID":6,
    "name":"BC"
  },
  {
    "optionID":7,
    "name":"CA"
  },
  {
    "optionID":8,
    "name":"CO"
  },
  {
    "optionID":9,
    "name":"CT"
  },
  {
    "optionID":11,
    "name":"DE"
  },
  {
    "optionID":12,
    "name":"FL"
  },
  {
    "optionID":13,
    "name":"GA"
  },
  {
    "optionID":14,
    "name":"HI"
  },
  {
    "optionID":16,
    "name":"ID"
  },
  {
    "optionID":17,
    "name":"IL"
  },
  {
    "optionID":18,
    "name":"IN"
  },
  {
    "optionID":15,
    "name":"IA"
  },
  {
    "optionID":19,
    "name":"KS"
  },
  {
    "optionID":20,
    "name":"KY"
  },
  {
    "optionID":21,
    "name":"LA"
  },
  {
    "optionID":25,
    "name":"ME"
  },
  {
    "optionID":23,
    "name":"MB"
  },
  {
    "optionID":24,
    "name":"MD"
  },
  {
    "optionID":22,
    "name":"MA"
  },
  {
    "optionID":26,
    "name":"MI"
  },
  {
    "optionID":27,
    "name":"MN"
  },
  {
    "optionID":29,
    "name":"MS"
  },
  {
    "optionID":28,
    "name":"MO"
  },
  {
    "optionID":30,
    "name":"MT"
  },
  {
    "optionID":34,
    "name":"NE"
  },
  {
    "optionID":42,
    "name":"NV"
  },
  {
    "optionID":31,
    "name":"NB"
  },
  {
    "optionID":36,
    "name":"NH"
  },
  {
    "optionID":37,
    "name":"NJ"
  },
  {
    "optionID":39,
    "name":"NM"
  },
  {
    "optionID":43,
    "name":"NY"
  },
  {
    "optionID":35,
    "name":"NF"
  },
  {
    "optionID":32,
    "name":"NC"
  },
  {
    "optionID":33,
    "name":"ND"
  },
  {
    "optionID":41,
    "name":"NT"
  },
  {
    "optionID":40,
    "name":"NS"
  },
  {
    "optionID":38,
    "name":"NU"
  },
  {
    "optionID":44,
    "name":"OH"
  },
  {
    "optionID":45,
    "name":"OK"
  },
  {
    "optionID":46,
    "name":"ON"
  },
  {
    "optionID":47,
    "name":"OR"
  },
  {
    "optionID":48,
    "name":"PA"
  },
  {
    "optionID":49,
    "name":"PE"
  },
  {
    "optionID":50,
    "name":"PR"
  },
  {
    "optionID":51,
    "name":"QC"
  },
  {
    "optionID":52,
    "name":"RI"
  },
  {
    "optionID":55,
    "name":"SK"
  },
  {
    "optionID":53,
    "name":"SC"
  },
  {
    "optionID":54,
    "name":"SD"
  },
  {
    "optionID":56,
    "name":"TN"
  },
  {
    "optionID":57,
    "name":"TX"
  },
  {
    "optionID":58,
    "name":"UT"
  },
  {
    "optionID":60,
    "name":"VT"
  },
  {
    "optionID":59,
    "name":"VA"
  },
  {
    "optionID":61,
    "name":"WA"
  },
  {
    "optionID":10,
    "name":"DC"
  },
  {
    "optionID":63,
    "name":"WV"
  },
  {
    "optionID":62,
    "name":"WI"
  },
  {
    "optionID":64,
    "name":"WY"
  },
  {
    "optionID":65,
    "name":"YT"
  }
]
```

bathroom_type_id | listOrder | name | visible | count
-----------------|-----------|------|---------|------
0 | 0 | Any | TRUE | 0
1 | 2 | 1 Bath | TRUE | 1
2 | 3 | 1 1/2 Bath | FALSE | 1
3 | 5 | 2 Baths | TRUE | 2
4 | 6 | 2 1/2 Bath | FALSE | 3
5 | 7 | 3 Baths | TRUE | 3
6 | 8 | 3 1/2 Bath | FALSE | 4
7 | 9 | 4 Baths | TRUE | 4
8 | 10 | 4 1/2 Bath | FALSE | 5
9 | 11 | 5 Baths | FALSE | 5
10 | 12 | 5 1/2 Bath | FALSE | 6
11 | 13 | 6 Baths | FALSE | 6
12 | 14 | 6 1/2 Bath | FALSE | 7
13 | 15 | 7 Baths | FALSE | 7
14 | 16 | 7 1/2 Bath | FALSE | 8
15 | 17 | 8 Baths | FALSE | 8
16 | 18 | 8 1/2 Bath | FALSE | 9
17 | 21 | No Bathroom | FALSE | 0
18 | 20 | Private Bathroom | FALSE | -1
19 | 19 | Shared Bathroom | FALSE | -2
20 | 1 | 1/2 Bath | FALSE | 1
21 | 22 | Baths N/A | FALSE | 0
22 | 4 | 1 3/4 Bath | FALSE | 1
23 | 2 | 3/4 Bath | FALSE | 1

