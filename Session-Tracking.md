## Session Tracking
> __`Note`__
>  
>  Session tracking is enabled from SDK version 2.11

### What is a session?
  * A session starts when the application comes to the foreground
  * A session ends when it moves to the background
  * On a `clearContact` call, the session is ended, and no new session is started
  * Also, the session is ended, and a new one is started when there is a `setContact` call, and a session was already started

### What is session tracking?
Session tracking connects the events of a contact to a session. It extends every event with a `sessionId` of the current session. 
If the application is in the background, there isn't any ongoing session, so the `sessionId` property will be omitted from the events.  

Emarsys SDK starts this automatically, no actions needed from the customers to enable session tracking.