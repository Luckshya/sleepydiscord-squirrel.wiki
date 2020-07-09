# Description

Discord message event

# Example

```squirrel
function onMessage(message);
```

* **Parameters**:
	* **message** [`SqDiscord.Message`](Class.SqDiscord.Message)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type