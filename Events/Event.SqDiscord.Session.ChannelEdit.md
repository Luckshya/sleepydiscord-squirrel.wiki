# Description

Discord channel edit event

# Example

```squirrel
function onChannelEdit(channel);
```

* **Parameters**:
	* **channel** [`SqDiscord.Channel`](Class.SqDiscord.Channel)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type
