# Description

Discord error event

# Example

```squirrel
function onError(errorCode, errorMessage);
```

* **Parameters**:
	* **errorCode** `string`
	* **errorMessage** `string`

# Note
It is only called when [ErrorEventEnabled](Enum.SqDiscordEvent) is set to `true`

# Note 
This event is not called directly, there is only one event [`onDiscordUpdate`](Event.SqDiscord.onDiscordUpdate) which is called. This is only available to provide argument information for this event type
