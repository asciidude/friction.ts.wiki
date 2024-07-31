# ClientUser
The `ClientUser` class is responsible for representing the client's authenticated user, containing various properties related to the user's account. It is, however, a `User` object in a separate `ClientUser` class, as they operate separately within the Discord API.

As this class cannot be instantiated directly, below are the properties you will find within it.

## Properties
* **snowflakeId (Snowflake):** A Snowflake instance representing the user's ID
* **username (string):** The username of the client user
* **discriminator (string):** The client's discriminator
* **tag (string):** The user's tag in the format username#discriminator
* **globalName (string | null):** The global name of the client user, if available
* **avatar (string | null):** The URL of the user's avatar, or null if avatarHash is not available
* **avatarHash (string | null)**: The hash of the user's avatar
* **bot (boolean):** Whether the client user is a bot
* **system (boolean):** Whether the client user is a system user
* **mfaEnabled (boolean):** Whether the client user has MFA enabled
* **banner (string | null):** The URL of the user's banner, or null if bannerHash is not available
* **bannerHash (string | null):** The hash of the user's banner
* **accentColor (number | null):** The accent color of the client user
* **locale (string):** The locale of the client user, defaults to 'en-US'
* **verified (boolean):** Whether the client user is verified
* **email (string | null):** The email of the client user, or null if not available
* **flags (number):** The flags the client user has
* **premium (number):** The premium type of the client user
* **publicFlags (number):** The public flags of the client user

## Methods
* `get id(): string`: Return the Id of the ClientUser

### Example 
```js
console.log(client.user!.id); /** '123456789012345678' */
```

## Example Usage
Whenever the client is authenticated, an instance of `ClientUser` is available through `client.user`:
```js
client.on('ready', () => {
    console.log(`Logged in as ${client.user!.tag}`);
    console.log(`User ID: ${client.user!.id}`);
    console.log(`Username: ${client.user!.username}`);
    console.log(`Discriminator: ${client.user!.discriminator}`);
    console.log(`Verified: ${client.user!.verified}`);
    console.log(`Avatar URL: ${client.user!.avatar}`);
});
```

**This class should never be created manually.**