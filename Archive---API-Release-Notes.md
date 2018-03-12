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
Previous HTTP_STATUS Response: [Error Msg] (200)  
New HTTP_STATUS Response: BAD_REQUEST (400)

v1/currencies or  
v1/leagues or  
v1/sports or  
v2/leagues or  
v2/sports---Server encountered error during processing  
Previous HTTP_STATUS Response: Internal server error (200)  
New HTTP_STATUS Response: INTERNAL_SERVER_ERROR (500)

v1/bets/parlay or  
v1/fixtures or  
v1/line/parlay or  
v1/line/teaser or  
v1/odds or  
v1/odds/parlay or  
v1/odds/teaser or  
v1/periods or  
v1/fixtures/special or  
v1/fixtures/special/settled---Accept header set to application/xm  
Previous HTTP Status Response: INVALID_REQUEST_DATA (400) (200)  
New HTTP Status Response: ACCEPT_TYPE_NOT_SUPPORTED (406)

Sr. No. 2:  
IMPROVEMENT: Invalid/missing base text for 'v1/translations' now return appropriate error message.

Sr. No. 3:  
FIX: Place Parlay Bet operation now returns 'LineNotAvailable' instead of 'OfflineEvent' message for a line that is no longer offered.

Sr. No. 4:  
FIX: For '/v1/odds/parlay?oddsFormat=Decimal', API now returns odds in requested format for 'Offline' events. It was earlier returning odds in American format for offline games.

Sr. No. 5:  
IMPROVEMENT: For all 500 error responses, where format is json, 'ref' field is returned which contains unique GUID. When contacting Pinnacle support, please include value for this ref field for quick response.

Sr. No. 6:  
FIX: For '/v1/line' calls, handicap is now mandatory irrespective of the casing of the betType parameter value. This doesn't apply for Moneyline.  

FUTURE IMPROVEMENT (Planned for December 15th 2016): Output of betId for duplicate UniqueRequestId when placing all types of bets. BetId will be the Id for the previously Accepted bet. For straight and parlay bets, the response structure will change as follows:   

Previous Response: HTTP Status Code 400

>            {
>                 "code": "DUPLICATED_REQUEST",
>                 "message": "Please use new uniqueRequestId."
>            }

New Response: HTTP Status Code 200 

>            {
>                 "status": "PROCESSED_WITH_ERROR",
>                 "errorCode": "DUPLICATED_REQUEST",
>                 "betId": 481392270,
>                 "uniqueRequestId": "dff9d834-87c4-46c7-8232-06a4dceff9dd"
>            }

For API client developers: Please implement handling for both old and new formats so your code will correctly handle the transition period.

***
### Version 7.6

Sr. No. 1:  
BUG: API returns XML on /odds and /fixtures when ContentType header value is XML and Accept header is not specified

Sr. No. 2:  
FEATURE: Add eventId filter to Get Odds and Get Fixtures call

Sr. No. 3:  
IMPROVEMENT: Get CANCELLED Bets performance improvement

***
### Version 7.5

Sr. No. 1:  
IMPROVEMENT: Change on the Get Odds behavior. Events and periods will appear in the response as per the matrix.

API Version 7.4---Yes---Get Odds snapshot for an event with all periods in the past  
API Version 7.4---Yes---Get Odds Delta for an event with all periods in the past

API Version 7.4---Yes---Get Odds snapshot for an event with at least one period in the future
API Version 7.4---Yes---Get Odds Delta for an event with at least one period in the future

API Version 7.5---No----Get Odds snapshot for an event with all periods in the past  
API Version 7.5---Yes*--Get Odds Delta for an event with all periods in the past

API Version 7.5---Yes---Get Odds snapshot for an event with at least one period in the future
API Version 7.5---Yes*--Get Odds Delta for an event with at least one period in the future

*Note: GetOdds will return empty period if the cutoff time is in the past, similar to following:  
>            {"periods": [{  
>                 "lineId": 314110088,  
>                 "number": 0,  
>                 "cutoff": "2016-06-22T21:00:00Z"  
>            }]}

Sr. No. 2:  
IMPROVEMENT: HTTP status/Response codes adjusted

Sr. No. 3:  
FEATURE: Added eventCount to Get Leagues and Get Sports response

Sr. No. 4:  
FEATURE: Added new operation Get Periods, to return all sport periods  
GET /v1/periods?sportid={sportid}

Sr. No. 5:  
IMPROVEMENT: PlaceBet (straight) operation returns accepted price (only for ACCEPTED bets)

Sr. No. 6:  
FEATURE: Added more currencies to the Get Currencies response
