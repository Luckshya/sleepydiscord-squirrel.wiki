# Description

Discord role delete event

# Example

```squirrel
function onRoleDelete(serverID, roleID);
```

* **Parameters**:
	* **serverID** `string`
	* **roleID** `string`

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type