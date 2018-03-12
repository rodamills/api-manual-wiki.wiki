**Table of Contents**

20-Sep-2017 Version 7.12  
27-Jul-2017 Version 7.11  
19-Jul-2017 Version 7.10  
03-May-2017 Version 7.9  
13-Dec-2016 Version 7.8  
10-Nov-2016 Version 7.7  
30-Aug-2016 Version 7.6  
21-Jul-2016 Version 7.5

***
### Version 7.12

Sr. No. 1:  
FEATURE: fixtures/settled now returns Team1ScoreSets and Team2ScoreSets for Tennis

Sr. No. 2:  
FIX: Odds and Fixtures now filters using the EventIds when the LeagueIds are not provided

Sr. No. 3:  
FIX: Translations should now properly handle "+" character from the querystring

Sr. No. 4:  
FIX: v2/leagues now returns "400 - Bad Request" when provided with invalid sportId

Sr. No. 5:  
FIX: Specials: Incorrect contestant prices in '/v1/odds/special'. '/v1/line/special' returns correct price.

***
### Version 7.11

Sr. No. 1:  
FEATURE: Support Live Delay for Live Soccer Games

***
### Version 7.10

**LINES API**

Sr. No. 1:  
FIX: 500 Internal Error on Get Parlay Line

Sr. No. 2:  
FIX: Incorrect Limits for certain customers on Get Line

Sr. No. 3:  
FEATURE: Add league name to the Get Fixtures response

**BETS API**

Sr. No. 1:  
FEATURE: New operation Get Betting Status

Sr. No. 2:  
FEATURE: isMaxStakeBet, new property in the Place Bet request 

Sr. No. 3:  
FEATURE: updateSequence, new property in the Get Bets response for all bet types.

***
### Version 7.9

Sr. No. 1:  
IMPROVEMENT: Performance optimizations when querying lines

Sr. No. 2:  
FIX: Parlay odds returning incorrect values

Sr. No. 3:  
FEATURE: New Contest Limits calculation

***
### Version 7.8

Sr. No. 1:  
FEATURE: NEW OPERATION ['/v1/cancellationReasons'] - Get cancellation reasons API call

Sr. No. 2:  
FEATURE: 'cancellationReason' field added to response for 'v1/bets', 'v1/fixures/settled' and 'v1/fixtures/special/settled' operations

***
### Version 7.7

Sr. No. 1:  
FIX: Appropriate HTTP STATUS CODE on error.

v2/leagues---Request Invalid  
Previous Response: [Error Msg] (200)  
New Response: BAD_REQUEST (400)

v1/currencies or  
v1/leagues or  
v1/sports or  
v2/leagues or  
v2/sports---Server encountered error during processing  
Previous Response: Internal server error (200)  
New Response: INTERNAL_SERVER_ERROR (500)

