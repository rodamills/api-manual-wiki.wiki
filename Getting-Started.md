### Step 1 - Sign Up

To get started, you would need to create an account.

Please note that in order to access Pinnacle API, the account must be funded.

### Step 2 - Get a List of Offered Sports and Leagues

You would need to get the list of sports from Get Sports operation. If you are interested in particular leagues, you can get all sport leagues by calling Get Leagues operation.

### Step 3 - Place Bet

To place a bet, please check the sections How to place a straight bet and How to place a parlay bet

### Step 4 - Get Bets

To check the status of the placed bet, you need to call Get Bets operation. The recommended way is to use betId.
For bets on live events that are in PENDING_ACCEPTANCE state, you can call Get Bets every 5 sec to get the new status of the bet, if accepted or rejected.
