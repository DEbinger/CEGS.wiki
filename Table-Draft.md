| ITINERARY | TYPE |
|---|---|
|ID | |
|USER| Integer, FK to User |
|FLIGHT| Integer, FK to Flight|
|HOTEL| Integer, FK to Hotel |
|CAR| Integer, FK to Car |
|GALLERY| Integer, FK to Gallery |

| ***GALLERY***| **TYPE** | 
|---|---|
ID | 
ITINERARY |
USER |

| ***FLIGHT***| **TYPE** | 
|---|---|
ID | 
ORIGIN | String
DESTINATION | String
DATE | Date
ADULTCOUNT | Integer
INFANTINLAPCOUNT | Integer
INFANTINSEATCOUNT | Integer
CHILDCOUNT | Integer
SENIORCOUNT | Integer
REFUNDABLE | Boolean
USER | key

| ***HOTEL***| **TYPE** | 
|---|---|
ID | 
LOCATION | String
CHECK_IN | Date
CHECK_OUT | Date
AMENITY | String
ITINERARY | Integer
USER | 

| ***CAR***| **TYPE** | 
|---|---|
ID | 
LOCATION | String
PICK_UP | Date
DROP_OFF | Date
VEHICLE | String
ITINERARY | Integer
USER |

| ***USER***| **TYPE** |
|---|---|
ID | 
NAME | String
EMAIL | String
PASSWORD | String
SECURITY_QUESTION | String