# Process

You can start training process, after completing [setup](https://github.com/jokio/joker-bot/wiki/Training-%7C-Basic-setup) successfully.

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

## Commands
Let's check available commands

### reset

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
* `r1_ONLY9_SPEC_RANDX_1`
* `r1_ONLY9_SPEC_RANDX_1`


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