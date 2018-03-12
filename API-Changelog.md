### January 4, 2018 - Lines API

Sr. No. 1:  
FIX: v1/odds/special - When contestant line is no longer offered, delta calls on API should return contestant line with null price

Sr. No. 2:  
FIX: v1/line/special - API incorrectly returns successful response for offline events and when wager cutoff is in the past

Sr. No. 3:  
FIX: /v1/line/special returns {"status": "OFFLINE"} when a contestant line is not offered (price = null)

Sr. No. 4:  
FIX: v1/fixtures/settled for Tennis sometimes returns negative value for team1ScoreSets and team2ScoreSets fields

### December 21, 2017 - Lines API

Sr. No. 1:  
FIX: /v1/fixtures/special - eventId filtering not working

### October 11, 2017 - Bets API

Sr. No. 1:  
FEATURE: New operation /v2/bets/straight  
New feature (fillType), give more flexibility to the client when specifying stake amount.  
When betting on events with live delay, bet id is not in the response. Client has to use uniqueRequestId to check if the bet was accepted or not, by calling v2/bets?uniqueRequestIds={,}. For danger zone live betting, we still return betId in the response.  
In case of successful place bet call, we return bet object now.  
Status NOT_ACCEPTED is introduced as a replacement of REJECTED.  
_For more details_, see https://pinnacleapi.github.io/betsapi#operation/Bets_StraightV2  

Sr. No. 2:  
FEATURE: New operation /v2/bets/straight  
Query bets by uniqueRequestId is now supported in /v2/bets only.  
For more details see https://pinnacleapi.github.io/betsapi#tag/Get-Bets

Sr. No. 3:  
BUGFIX: Place bet operations return proper error in case of zero stake

Sr. No. 4:  
DECOMMISSION: /v1/bets/place will be decommissioned January 15th 2018, please migrate to /v2/bets/straight

Sr. No. 5:  
DECOMMISSION: /v1/bets will be decommissioned January 15th 2018, please migrate to /v2/bets  