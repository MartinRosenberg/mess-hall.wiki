The original choice for providing WebSocket functionality was Socket.io, for a few reasons:

1. It's by far the most popular choice, featured in nearly every article on the topic of WebSockets and chat apps.
2. It offers both server-side (`socket.io`) and client-side (`socket.io-client`) tooling.
3. It has a fairly friendly API.

However, it also turned out to be a poor choice.

1. More often than not, messages just... didn't get to the server. There's probably a solution for this out there somewhere, but with the limited information it was giving me (i.e. the messages just not being there on the server end), it wasn't worth trying to solve in the time I had. Because:
2. It's outdated. Socket.io is from before WebSocket implementation was standard in browsers. So it starts with other things and upgrades to WebSockets when possible. These days, WebSockets should be the initial choice, maybe with fallbacks if support for old browsers is called for. And,
3. Like Express, it's bigger and slower than it needs to be.

So I replaced it. For now, I'm using `ws`, which is a minimal (and fast) server-side-only wrapper, which also has fairly wide support, including a little ecosystem of its own. In the future, it would be nice to have something that works on the client side; bonus points for something that, like socket.io, works for both server and client.