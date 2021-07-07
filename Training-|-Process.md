# Process

You can start training process, after completing [setup](https://github.com/jokio/joker-bot/wiki/Training-%7C-Basic-setup) step successfully.

To call simulator commands you will need to publish nats messages and you will receive results via nats as well.

Example (using nats cli):
```
nats req server.reset room1_STANDARD_200__1
```

Subject has always the format: `[SERVER_NAME].[COMMAND]`
Message differs based on the command, you will find details about it in this doc.


There are two commands you will need for training:
* `reset`  - to reset room state
* `action` - to select the action and get updated state

## reset - Command

Message format:  `[RoomUniqueId]_[GameType]_[Dring]_[RandomSeed]_[BotPlayerPosition]`

GameTypes:
```
STANDARD - 12345678 9999 87654321 9999
ONLY9    - 9999 9999 9999 9999
QUICK    - 9999
LUCKY4   - 1234 4321 1234 4321
```

Dring Options:
```
200
500
1000
SPEC
200/500
```

BotPlayerPositions:
```
1  -  first player in the list
2
3
4  -  last player in the list
```

Examples:
* `nats req server.reset r1_ONLY9_SPEC_RANDX_1`
* `nats req server.reset r2_STANDARD_200_RANDX_3`


As a result you will receive object like this:
```
{
  state: GameStatePlayerPerspective
  isRoundFinished: boolean
  isSectionFinished: boolean
  isGameFinished: boolean
}
```
Check [GameStatePlayerPerspective](https://gist.github.com/playerx/607bf9151858c699f5ac4fe751e510b8) details.

## action - Command

Message format:  `[RoomUniqueId]_[ActionId]`

Here is the list of all (71) possible actions:
```ts
[
   "0 - BID_0",
   "1 - BID_1",
   "2 - BID_2",
   "3 - BID_3",
   "4 - BID_4",
   "5 - BID_5",
   "6 - BID_6",
   "7 - BID_7",
   "8 - BID_8",
   "9 - BID_9",
   "10 - TRUMP_Hearts",
   "11 - TRUMP_Diamonds",
   "12 - TRUMP_Spades",
   "13 - TRUMP_Clubs",
   "14 - TRUMP_None",
   "15 - CARD_Hearts_6",
   "16 - CARD_Hearts_7",
   "17 - CARD_Hearts_8",
   "18 - CARD_Hearts_9",
   "19 - CARD_Hearts_10",
   "20 - CARD_Hearts_Jack",
   "21 - CARD_Hearts_Queen",
   "22 - CARD_Hearts_King",
   "23 - CARD_Hearts_Ace",
   "24 - CARD_Diamonds_6",
   "25 - CARD_Diamonds_7",
   "26 - CARD_Diamonds_8",
   "27 - CARD_Diamonds_9",
   "28 - CARD_Diamonds_10",
   "29 - CARD_Diamonds_Jack",
   "30 - CARD_Diamonds_Queen",
   "31 - CARD_Diamonds_King",
   "32 - CARD_Diamonds_Ace",
   "33 - CARD_Spades_6",
   "34 - CARD_Spades_7",
   "35 - CARD_Spades_8",
   "36 - CARD_Spades_9",
   "37 - CARD_Spades_10",
   "38 - CARD_Spades_Jack",
   "39 - CARD_Spades_Queen",
   "40 - CARD_Spades_King",
   "41 - CARD_Spades_Ace",
   "42 - CARD_Clubs_6",
   "43 - CARD_Clubs_7",
   "44 - CARD_Clubs_8",
   "45 - CARD_Clubs_9",
   "46 - CARD_Clubs_10",
   "47 - CARD_Clubs_Jack",
   "48 - CARD_Clubs_Queen",
   "49 - CARD_Clubs_King",
   "50 - CARD_Clubs_Ace",
   "51 - CARD_Spades_Joker_Want",
   "52 - CARD_Spades_Joker_Want_Hearts",
   "53 - CARD_Spades_Joker_Want_Diamonds",
   "54 - CARD_Spades_Joker_Want_Spades",
   "55 - CARD_Spades_Joker_Want_Clubs",
   "56 - CARD_Spades_Joker_Take",
   "57 - CARD_Spades_Joker_Takes_Hearts",
   "58 - CARD_Spades_Joker_Takes_Diamonds",
   "59 - CARD_Spades_Joker_Takes_Spades",
   "60 - CARD_Spades_Joker_Takes_Clubs",
   "61 - CARD_Clubs_Joker_Want",
   "62 - CARD_Clubs_Joker_Want_Hearts",
   "63 - CARD_Clubs_Joker_Want_Diamonds",
   "64 - CARD_Clubs_Joker_Want_Spades",
   "65 - CARD_Clubs_Joker_Want_Clubs",
   "66 - CARD_Clubs_Joker_Take",
   "67 - CARD_Clubs_Joker_Takes_Hearts",
   "68 - CARD_Clubs_Joker_Takes_Diamonds",
   "69 - CARD_Clubs_Joker_Takes_Spades",
   "70 - CARD_Clubs_Joker_Takes_Clubs"
]
```

As a result you will receive the same type of object:
```
{
  state: GameStatePlayerPerspective
  isRoundFinished: boolean
  isSectionFinished: boolean
  isGameFinished: boolean
}
```

Examples:
* `nats req server.action r1_17`
* `nats req server.action r2_2`