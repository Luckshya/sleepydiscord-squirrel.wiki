# Description

Discord server edit event

# Example

```squirrel
function onServerEdit(server);
```

* **Parameters**:
	* **server** [`SqDiscord.Server`](Class.SqDiscord.Server)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type