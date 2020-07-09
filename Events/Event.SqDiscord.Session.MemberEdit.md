# Description

Discord member edit event

# Example

```squirrel
function onMemberEdit(serverID, user, roles, nick);
```

* **Parameters**:
	* **serverID** `string`
	* **user** [`SqDiscord.User`](Class.SqDiscord.User)
	* **roles** `array` *An array containing roleIDs of user as `string`*
	* **nick** `string`
	
# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type