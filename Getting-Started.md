GMod Media Player was designed to be very easy to setup and only requires a few lines of code to get started. A media player will most often be used in one of two ways; either used globally or attached to an entity.

#### Global Media Player

A global media player is most similar to what server owners may refer to as a "jukebox." Media will be broadcasted to all players on the server.

The first step in creating a global media player is creating the media player object. The following code creates a media player using the identifier `global` which will always be available on the client and server.

```lua
-- Shared Lua file
GlobalPlayer = MediaPlayer.Create( 'global' )
```

`GlobalPlayer` now stores a reference to the media player. The next step would be to create a user interface that players can interact with to request and view queued media.

#### Entity Media Player

In some cases, media may want to be localized to a certain entity within the game world. An example might be a  television or theater.

The interface closely follows that of installing and setting up a data table.