Welcome to the Recipe Spelunker wiki!

Recipe Spelunker is a C++1z game engine where the two primary goals are separation of client and server and maximum modularity. The client is effectively a render target that the server draws to, and knows nothing of any of the inner workings of the game (other than the bare basics). The name "Recipe Spelunker" is a play-on-words for a certain popular indie game. "Resplunk" is shorthand.

**This project is currently in early development stages and everything is in flux - it is not ready for use.**

For compilation instructions, see [[Compilation]].

# Server
The server is located in the `server` branch.
## Concepts
* [[Exceptions]]
* [[Event Handling]]
* [[Cloning]]
* [[Threading]]

# Client
The client is located in the `client` branch. It depends on [Magnum](https://github.com/mosra/magnum) for rendering.