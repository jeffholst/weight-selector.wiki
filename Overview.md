# Goal
    
The goal of this program is to assist a weightlifter by automatically identifying the weight plates needed for a specific weight goal.

```
Left Side Plates                             Right Side Plates
          _                                       _
    _  _ | |                                     | | _  _
   | || || |               BARBELL               | || || |
 =H| || || |=====================================| || || |H=
   |_||_|| |                                     | ||_||_|
         |_|                                     |_|
```

The program should identify the following scenarios.

1. plates required to produce target weight (if possible)
1. plates required to produce nearest weight that is less than target weight
1. plates required to produce nearest weight that is greater than target weight

# Rules

1. the weight of the barbell itself must be included in the solution
1. the plates used on each side of the barbell must mirror each other exactly (i.e. same number of plates and sizes on each side)
1. only the barbell and weight plates provided in the input may be used

# Examples

## Example 1
### Target: 135 lbs

### Weight Set
```
qty(1) 45 lb Olympic weight bar
qty(2) 45 lb weight plates
qty(2) 25 lb weight plates
qty(2) 10 lb weight plates
qty(4) 5 lb weight plates
qty(2) 2.5 lb weight plates
```
### Exact Match
#### Solution: 135 lbs
```
qty(1) 45 lb bar
qty(2) 45 lb plates
```

_Note: Other solutions exist, but the above solution is the only valid response because it uses the least number of plates._

### Closest Match < Target Weight
#### Solution: 130 lbs
```
qty(1) 45 lb bar
qty(2) 35 lb plates
qty(2) 5 lb plates
qty(2) 2.5 lb plates
```
### Closest Match > Target Weight
#### Solution: 140 lbs
```
qty(1) 45 lb bar
qty(2) 45 lb plates
qty(2) 2.5 lb plates
```
## Example 2
### Target: 145 lbs

### Weight Set
```
qty(1) 45 lb Olympic weight bar
qty(2) 45 lb weight plates
qty(4) 25 lb weight plates
qty(2) 10 lb weight plates
```
### Exact Match
#### Solution: 145 lbs
```
qty(1) 45 lb bar
qty(4) 25 lb plates
```
### Closest Match < Target Weight
#### Solution: 135 lbs
```
qty(1) 45 lb bar
qty(2) 45 lb plates
```
### Closest Match > Target Weight
#### Solution: 155 lbs
```
qty(1) 45 lb bar
qty(2) 45 lb plates
qty(2) 10 lb plates
```
## Example 3
### Target: 90 lbs

### Weight Set
```
qty(1) 45 lb Olympic weight bar
qty(2) 45 lb weight plates
qty(2) 25 lb weight plates
qty(2) 10 lb weight plates
qty(2) 5 lb weight plates
```
### Exact Match
#### Solution: Not possible

### Closest Match < Target Weight
#### Solution: 75 lbs
```
qty(1) 45 lb bar
qty(2) 10 lb plates
qty(2) 5 lb plates
```
### Closest Match > Target Weight
#### Solution: 95 lbs
```
qty(1) 45 lb bar
qty(2) 25 lb plates
```
# Input

**barWeight**: weight of the barbell

**targetWeight**: total desired weight

**weightSet**: description of the barbell and weight plates available

* **barWeight** and **targetWeight** are integers or floating point numbers with no more than 2 decimals
* **weightSet** is a JSON object as described below.  Plates must be in descending order and not duplicated

```
// qty(1) 45 lb bar
// qty(2) 45 lb weight plates
// qty(2) 25 lb weight plates
// qty(4) 2.5 lb weight plates

{  
   "bar":45,
   "plates":[  
      {  
         "size":45,
         "qty":2
      },
      {  
         "size":25,
         "qty":2
      },
      {  
         "size":2.5,
         "qty":4
      }
   ]
}
```

# Output

```
// response is index based
// index '1' = exact match results
// index '2' = less than results
// index '3' = greater than results

// response should include all plates from original input
// plates:qty shows should be 0 for no plates or the total number of plates used in the solution

// error '0' = no error, match was made
// error '1' = had error, no match was made

{  
   "response":[  
      {  
         "index":1, // exact match
         "error":0,
         "result":{  
            "bar":45,
            "plates":[  
               {  
                  "size":45,
                  "qty":2
               },
               {  
                  "size":25,
                  "qty":0
               },
               {  
                  "size":2.5,
                  "qty":0
               }
            ]
         }
      },
      {  
         "index":2, // less than solution
         ...
      },
      {  
         "index":3, // greater than solution
         ...
      }
   ]
}
```

# Constraints

0 < **barWeight** < 501
0 < **targetWeight** < 10,000

**weightSet**
* plates must be in descending order
* plates sizes should not be duplicated

