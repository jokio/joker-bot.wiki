## Requirements:
* nodejs installed on the machine, recommended v16+ - https://nodejs.org/en/
* nats-server installed on the machine, please DO NOT use docker image, it's 2x times slower - https://docs.nats.io/nats-server/installation

## How to run:
Once you will have all required software installed on the machine you can run the following commands:

### 1. Start nats-server
```
❯ nats-server
```
You should see the output something like this:
```
[16681] 2021/07/07 13:44:53.359548 [INF] Starting nats-server
[16681] 2021/07/07 13:44:53.359638 [INF]   Version:  2.2.2
[16681] 2021/07/07 13:44:53.359642 [INF]   Git:      [not set]
[16681] 2021/07/07 13:44:53.359650 [INF]   Name:     ...
[16681] 2021/07/07 13:44:53.359653 [INF]   ID:       ...
[16681] 2021/07/07 13:44:53.360388 [INF] Listening for client connections on 0.0.0.0:4222
[16681] 2021/07/07 13:44:53.360704 [INF] Server is ready
```

### 2. Start joker server simulator
* Clone this repo: `git clone git@github.com:jokio/joker-bot.git`
* Go to the joker-bot repo's directory: `cd joker-bot`
* Run the node process: `node simulator/main.js`

You should see the output:
```
✅ Joker Server simulater started:  http://localhost:7000
✅ Listening nats commands at:      nats://localhost:4222

  Registered nats routes:
  * server.reset
  * server.action
```

## State & Actions
You will find all bot actions at: 
* http://localhost:7000/game/all-actions

And here is the state declaration you will receive: 
* https://gist.github.com/playerx/607bf9151858c699f5ac4fe751e510b8
