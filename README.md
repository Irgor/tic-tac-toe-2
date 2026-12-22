# Tic-tac-toe 2

Tic-tac-toe where every square is another game of tic-tac-toe. Two players, online, live.

**[Play it here](https://tic-tac-toe-2-nine.vercel.app)**

Write a match name, send the same name to a friend and you are in the same game. The server is free and sleeps, so the first connection can take a minute.

## Rules

- The board has 9 small games. Win three in a row to win the big one.
- The square you play decides where your opponent plays next. Play the top right square, and they go to the top right game.
- If that game is already finished, they play in the same game you just played. If you just won it, they can choose any open one.

## How it works

The front end has the rules, and each small game is its own component. The players talk through [a small Socket.IO server](https://github.com/Irgor/tic-tac-toe-2-api) that passes the moves from one to the other.

## What I would do better today

- [ ] Use Socket.IO rooms. Today the server sends every move to everyone, and the browser ignores the ones from other matches
- [ ] Check the moves on the server, and not only in the browser
- [ ] Stop a third person from joining a match

## Stack

Angular 16, TypeScript, Socket.IO, Express.

## Run it

```bash
npm install
npm start
```

Open `http://localhost:4200`. It connects to the online server.

---

Built by [Igor Nascimento](https://github.com/Irgor)
