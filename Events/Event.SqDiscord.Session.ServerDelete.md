# Description

Discord server delete event

# Example

```squirrel
function onServerDelete(server);
```

* **Parameters**:
	* **server** [`SqDiscord.Server`](Class.SqDiscord.Server)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type
