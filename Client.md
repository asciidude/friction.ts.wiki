# Client
The `Client` class is responsible for managing the WebSocket connection and handling intents, extending the `EventEmitter` class, allowing it to emit and listen to events.

As a side note, `Events` is a enum of event names and should be used comparative to manually typing events in.

## Constructor
To use the `Client` class, you must first create a new instance with the following parameters:

`new Client(intents: Intents[] = [Intents.GUILD_MESSAGES])`

### Parameters
* **intents (optional):** An array of intents that the client should subscribe to. Defaults to `[Intents.GUILD_MESSAGES]`
> `Intents` is an export which is readily available, allowing for easier calculation of intents. Alternatively, you can input your own intents calculations.

### Example
```js
const client = new Client([Intents.GUILDS, Intents.GUILD_MESSAGES]);
```

## Client Properties
* `intents (number)`: The combined intents bit field that the client subscribes to
* `token (string)`: The token used to authenticate the client with the Discord API
* `user (ClientUser | undefined)`: The authenticated user's information, initially undefined and set once the client is authenticated

## Methods
* `login(token: string)`: Authenticate the client with the Discord API and establish a WebSocket connection

### Parameters
* `token (string)`: The client token used to authenticate the user

### Example
```js
client.login('your-bot-token');
```

## Usage Example
```js
import { Client, Intents, Events } = require('friction.ts');

const client = new Client([Intents.GUILDS, Intents.GUILD_MESSAGES]);

client.on(Events.Ready, () => {
    console.log(`Logged in as ${client.user!.username}`);
});

client.login('your-bot-token');
```