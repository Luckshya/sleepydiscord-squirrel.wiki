# Description

Discord member event

# Example

```squirrel
function onMember(serverID, member);
```

* **Parameters**:
	* **serverID** `string`
	* **member** [`SqDiscord.ServerMember`](Class.SqDiscord.ServerMember)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type