# Minimalist Chat Server in C (Linux)

A simple multi-client chat system implemented in C using POSIX sockets and `select()`.  
It allows multiple clients to connect to a central server and broadcast messages to each other.

---

## Features
- Multi-client chat server using `select()`
- Broadcasts messages from one client to all others
- Graceful shutdown with `Ctrl+C`
- Echoes back messages to the sender as well
- Minimal code, no external libraries required
