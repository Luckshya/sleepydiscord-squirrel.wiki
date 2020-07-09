# Description

Discord member remove event

# Example

```squirrel
function onMemberRemove(serverID, user);
```

* **Parameters**:
	* **serverID** `string`
	* **user** [`SqDiscord.User`](Class.SqDiscord.User)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type
