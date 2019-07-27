Extends `User`.

### Event: 'raceMenuShow'
Emitted when `Bot` sees the character creation menu.
```js
bot.on('raceMenuShow', async () => {
  bot.sendLook(new Look('Argonian', 'Female'));
});
```

### Event: 'spawn'
Emitted when `Bot` sees self spawn.
* `pos` - An array representing XYZ coordinates.
* `angleZ` - An angle in degrees.
* `cellOrWorld` - FormID of Cell or WorldSpace (0x0000003c for Tamriel).
```js
bot.on('spawn', async (pos, angleZ, cellOrWorld) => {
  if (cellOrWorld === 0x0000003c) {
    console.log('spawned in Tamriel at', pos);
  }
});
```

## Event: 'despawn'
Emitted when `Bot` sees self despawn (exiting to main menu).
```js
bot.on('despawn', async () => {
  console.log('despawned');
});
```

## .getWorldState()
Dumps state of the world seen by `Bot`.
```js
let state = await bot.getWorldState();
console.log(state);
/*
{
  localActorId: Number,
  actors: [{
    movement: Movement,
    look: Look | Null,
    lastAnimEvent: String,
    numMovementChanges: Number,
    numAnimEvents: Number
  }, ...]
}
*/
```