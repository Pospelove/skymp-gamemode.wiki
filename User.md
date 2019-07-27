All methods of `User` return promises or promise-like objects. It's recommended to use them with `await` keyword:
```js
await someUser.showBrowserWindow(someWindow);
```

### Property: 'id'
Read-only string property representing the unique id of the `User`.

### .showBrowserWindow(window)
Makes `BrowserWindow` visible for this user.

### .hideBrowserWindow(window)
Makes `BrowserWindow` invisible for this user.

### .sendCustomPacket(targetSystem, data)
Sends a custom packet to this user.
* `targetSystem` - String. Should represent one of the systems in your gamemode.
* `data` - A serializable object with the information you want to be sent to the client.

### .setActor(actor)
Changes the `Actor` controlled by this user.
* `actor` - An instance of `Actor` or `null` (Null value forces Skyrim to exit to the main menu).