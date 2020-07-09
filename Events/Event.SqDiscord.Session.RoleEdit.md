# Description

Discord role edit event

# Example

```squirrel
function onRoleEdit(serverID, role);
```

* **Parameters**:
	* **serverID** `string`
	* **role** [`SqDiscord.Role`](Class.SqDiscord.Role)

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type