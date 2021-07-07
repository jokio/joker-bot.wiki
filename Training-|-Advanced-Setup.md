## Scaling

When you have multi-core CPU, you may need to scale nodejs processes for better performance

You will need to run `nats-server` the same way as we did in [Basic Setup](https://github.com/jokio/joker-bot/wiki/Training-%7C-Basic-setup). Next you should run the nodejs process by using command like this:
```
NAME=server1 node simulator/main.js
```
```
NAME=server2 node simulator/main.js
```
This way both processes will register unique routes in nats and full commands will look like this:
```
nats req server1.reset room1_STANDARD_200__1
```
```
nats req server2.reset room2_STANDARD_200__1
```