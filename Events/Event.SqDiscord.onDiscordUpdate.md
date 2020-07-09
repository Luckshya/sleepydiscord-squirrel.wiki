# Description

Discord update event

# Example

```squirrel
function onDiscordUpdate(connID, eventType, ...)
```

* **Parameters**:
	* **connID** `integer`
	* **eventType** `integer` [`SqDiscordEvent`](Enum.SqDiscordEvent)
	* **...** variable number of arguments depending on the type of event (see other events to check arguments of different type of events)