# Meme Vault

## Wire Frame of UI

[Source](https://excalidraw.com/#json=a_QS2AmxmmMNCFAoU9-PP,W1yWjtJ_ACfRuJLhAzwAyw)

[Screenshot](./WireFrame.md)
## [Component Data Flow](./DataFlow.md)

A class diagram that shows tRPC routes and how the client state is managed.
Route info and app context providers are represented as the app class.
Edges going from the database are tRPC queries.
Edges connecting components show data passed as props or useState hooks.

## [Database ERM diagram](./ERM.md)

A conventional SQL database diagram. For now there is only one table.
Also lists procedures for the tRPC router.