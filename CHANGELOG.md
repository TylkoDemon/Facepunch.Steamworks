# Changelog

All notable changes to this fork are documented in this file.

## [Unreleased]

### Changed

- `SocketManager.Receive` reads the received message pointers from a stack-allocated buffer instead of a native allocation per poll.
- `SocketManager` reads each received message through its pointer instead of marshalling a copy of the message struct.
- `Connection.SendMessages` sends one payload to many connections with one native copy, a reference count and the Steam lane set per message.
- The Steam callback debug text is formatted only while a debug hook is installed; the default path no longer reflects over every callback.

