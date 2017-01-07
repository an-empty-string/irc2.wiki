This is an attempt at laying out the ircd architecture.

# Server abstraction
A reasonable target to hit to avoid global state is to (theoretically) allow multiple ircds to run in the same process. In order to do that, we need a server state object, which will include:
- A client manager
- A channel manager
- Server configuration
- Probably other things that I'm missing

The server state can thus be passed around as necessary without making anything too global.

# Client abstraction
Clients represent incoming connections. They'll be able to access the server state, and also can:
- send messages/numerics
- get a list of channels they belong to
- get a list of users that should receive messages about quits / nick changes / etc
- set their own state (nickname, user mode...)

## Client manager
Keeps track of clients, discards them when they are disconnected, and can look up clients by nickname.

# Channel abstraction
Channels are groups of users. They have a topic (along with data about who set it and when), a creation timestamp, and all kinds of modes (banlists, who is opped, channel key, is secret/not...)

## Channel manager
Keep track of channels, lookup by name, discard when no longer needed, broadcast to entire channel

# Events
How to handle them? How about handler functions that take a server/client/message, then do some operation on the server state (thus avoiding any global state)? Can use message pattern matching like the irc2 client does to make this a little easier.