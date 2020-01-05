Welcome to the liapi wiki!

The module can be used in three ways.

# Installation

## As a Node.js module

Needs local installation:

`npm install liapi`

Usage:

```javascript
let { login } = require('liapi')

login(username, password)
```

## As a command interpreter

Needs global installation:

`npm install liapi -g`

Usage ( at the command prompt ):

`liapicli login username password`

## As a GUI

Needs global installation:

`npm install liapi -g`

Usage ( at the command prompt ):

`liapigui`

This will open up a browser window, in which you can see the state and issue commands.

# API

## login

Logs in the user, obtains the cookie and stores it in `state.json`.

## jointourney

Joins a tourney.

## createtourney

Creates a tourney. Upon success the tourney create parameters are saved in `state.json`.

Tourneys are created from a username and a template. There is always a `default` template in `state.json`. You can copy it and add it to to `state.templates` under a new id. Edit the parameters, then you can use this id for creating a custom tournament.

```javascript
{
"templates": {
    "default": {
      "name": "Short Bullet Tourney",
      "clockTime": "2",
      "clockIncrement": "0",
      "minutes": "45",
      "waitMinutes": "5",
      "variant": "standard",
      "rated": "true",
      "position": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1",
      "password": "",
      "conditions.teamMember.teamId": "",
      "conditions.minRating.rating": "",
      "conditions.minRating.perf": "",
      "conditions.maxRating.rating": "",
      "conditions.maxRating.perf": "",
      "conditions.nbRatedGame.nb": "",
      "conditions.nbRatedGame.perf": "",
      "berserkable": "true",
      "startDate": "",
      "teamBattleByTeam": ""
    }
  }
}
```