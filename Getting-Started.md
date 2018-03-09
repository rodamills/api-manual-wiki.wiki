**Step 1 - Sign Up**

To get started, you would need to create an account.

Please note that in order to access Pinnacle API, the account must be funded.

**Step 2 - Get a List of Offered Sports and Leagues**

You would need to get the list of sports from `Get Sports` operation. 

If you are interested in particular leagues, you can get all sport leagues by calling `Get Leagues` operation.

**Step 3 - Place Bet**

To place a bet, please check the sections _How to place a straight bet_ and _How to place a parlay bet_

**Step 4 - Get Bets**

To check the status of the placed bet, you need to call `Get Bets` operation and the recommended way is to use `betId`.

For bets on live events that are in `PENDING_ACCEPTANCE` state, you can call `Get Bets` every 5 sec to get the new status of the bet, if accepted or rejected.

***
## How to Place a Straight Bet
***

**Step 1 - Call Get Fixtures operation**

This will return the list of events that are currently offered. To get updates, use delta requests (with `since` parameter)

**Step 2 - Call Get Odds operation**

This will return the list of odds that are currently offered. To get updates, use delta requests (with `since `parameter)

**Step 3 - Get Line (optional)**

Call `Get Line` operation if you need exact limits or if you are interested in a specific line. 

Please note that the limits in the `Get Odds` response are general limits.

**Step 4 - Place Bet**

To place a bet, you need to call `Place Bet` operation.

To place a bet, you need to call _Place Bet_ operation.

To place a bet, you need to call **Place Bet** operation.

Table shows how to do mapping of Get Odds operation response to `Place Bet `and `Get Line` request.

-image-

If you call `Get Line` operation, use the `lineId` (`altLineId`) from the response.

A period in an event is open for betting if:

1. Get Fixtures Response -> `Event Type` -> status has a value 1 or 0
2. Event period has odds in `Get Odds` response
3. Get Odds Response -> `Period Type` -> cutoff is in the future.

Please note that for live events, odds change quite frequently as well as the event status, from O/I to H and vice versa. Due to these frequent changes, it’s possible that you will be getting status `NOT_EXISTS` in the `Get Line` response more often than for the dead ball events.


