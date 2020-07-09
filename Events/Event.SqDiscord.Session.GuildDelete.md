# Description

Discord guild delete event

# Example

```squirrel
function onGuildDelete(guild);
```

* **Parameters**:
	* **guild** [`SqDiscord.Guild`](Class.SqDiscord.Guild)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type