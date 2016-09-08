We support two types of events tracking. One is real-time events and the other one is batched events (bulk events)

The events called inside SDK is always considered as a batch event.

For all the events the developer implement has the flexibility to specify if it is a real-time event or we should send it in next batch. Each method has an argument that asks the developer whether this event needs to be batched or not. You can find this argument at the end of each method's arguments list.

## Batched events ##

The events that can be sent to bulk event API along with other events. The events marked as batch events will get added into a queue when the method is called. In every 30 min (if not changed by developer) or whenever the app gets restarted, we will take the events from this queue and will create batches of requests (each one with size 100). These batch of events will then be sent to bulk event API.

## Real-time events ##

The events that are sent right away when the method is called. If internet is available, the event will be sent right away when the method is called. If there is some issue with internet or if the api call fails, this event will be stored in a queue which later will be used as first priority events when next batch is created.
