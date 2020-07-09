# Description

Discord disconnect event

# Example

```squirrel
function onDisconnect();
```

# Note
It is called when discord bot disconnects i.e will also be called if reconnect happens (disconnect + connect)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type