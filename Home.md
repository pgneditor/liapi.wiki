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