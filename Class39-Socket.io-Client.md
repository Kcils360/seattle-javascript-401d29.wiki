Today's reading was about combining the magic of React with the real-time communication of socket.io.  So cool!  These two tools pair so nicely together because of the event-driven nature of the two tools.  At its most basic, the app is set up like this:

- Socket is listening for an event from somewhere (server)
- .on(event) the socket fires a function which changes state in the app.
- React renders the app immediately based on the change of state.

From the reading:
"The first and most important method you will encounter while working with Socket.IO is on(). The on() method takes two arguments: the name of the event,an d a callback which will be executed after every connection event. on() is nothing more than a core Node.js method tied to the EventEmitter class."

It's this event-driven core that makes React pair so wonderfully with Socket.io to produce the feeling of real-time change in your app.  Neat!