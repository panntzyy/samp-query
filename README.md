# SA:MP Query

A lightweight Node.js wrapper around GameDig for querying SA:MP and open.mp servers.

It automatically tries multiple GameDig protocols and returns a clean JSON response.

## Features

- Automatic protocol fallback
- Supports SA:MP and open.mp
- Promise-based API
- Returns player list
- Server ping
- Gamemode
- Map
- Online status
- Clean JSON output

## Installation

```bash
npm install gamedig
```

Clone this repository or copy the module into your project.

## Usage

```js
const { querySAMP } = require('./query');

(async () => {
    const server = await querySAMP(
        'play.example.com',
        7777
    );

    console.log(server);
})();
```

## Response

```json
{
  "online": true,
  "name": "Lumyra Roleplay",
  "gamemode": "Roleplay",
  "map": "San Andreas",
  "players": 27,
  "maxPlayers": 200,
  "ping": 36,
  "playerList": [
    "Player1",
    "Player2"
  ]
}
```

## Offline Response

```json
{
  "online": false,
  "name": "Unknown",
  "gamemode": "Unknown",
  "map": "Unknown",
  "players": 0,
  "maxPlayers": 0,
  "ping": 0,
  "playerList": []
}
```

## API

### querySAMP(host, port)

| Parameter | Type | Description |
|-----------|------|-------------|
| host | String | Server IP or Domain |
| port | Number | Server Port |

Returns:

```js
Promise<Object>
```

## Example

```js
const { querySAMP } = require('./query');

querySAMP('127.0.0.1', 7777)
    .then(console.log)
    .catch(console.error);
```

## Requirements

- Node.js 18+
- gamedig

## License

MIT
