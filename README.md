# ft_irc - Internet Relay Chat Server
This project has been created as part of the 42 curriculum by [Your Name/Login].

## Description
ft_irc is a custom IRC (Internet Relay Chat) server developed in C++98. The goal of this project is to understand the mechanics of the TCP/IP protocol and the IRC standard (RFC) by creating a server capable of handling multiple simultaneous connections without forking.

The server allows users to authenticate, join channels, and communicate in real-time, just like an official IRC server. It implements essential features such as private messaging, channel management, and operator privileges.

## Key Features
- Multiplexed I/O: Uses a single poll() (or equivalent) to handle multiple clients simultaneously.
- Non-blocking I/O: All read/write operations are non-blocking to ensure server stability.
- Authentication: Password-protected access to the server.
- Channel Management: Creation of channels: ```join``` to join/create, ```leave``` to leave, and message broadcasting.
- Operator Commands: ```KICK```, ```INVITE```, ```TOPIC```, and ```MODE``` (with flags i, t, k, o, l).
- Robust Parsing: Handles partial data and fragmented commands (aggregation of packets).

## Instructions
### Compilation
The project requires a C++98 compliant compiler. Use the provided Makefile:
```bash
make
```
### Execution
Run the server by specifying a port and a password:
```bash
./ircserv <port> <password>
```
- port: The listening port (e.g., 6667).
- password: The required password for any client connection.

Stop the server:
```bash
ctrl-C
```
### Connecting a Client
You can use any standard IRC client (like Irssi, mIRC, or HexChat) to connect:
### Using Irssi
```bash
irssi
/connect localhost 6667 <password>
```
### For low-level testing, nc (netcat) can be used to simulate fragmented packets:
```bash
nc -C 127.0.0.1 6667
```
## Technical Choices
- I/O Multiplexing
- To comply with the "no-forking" rule and resource efficiency, the server uses a central event loop.
- Socket setup: A master socket is bound to the port and set to non-blocking mode.
- Select Loop: select() monitors the master socket for new connections and client sockets for incoming data.
- Buffer Management: Since data can arrive in fragments, each client has a dedicated buffer to aggregate strings until a \n or \r\n delimiter is found.

## Resources
[IRSSI Doc](https://irssi.org/documentation/)

[Sokcet programmation in C++](https://www.geeksforgeeks.org/cpp/socket-programming-in-cpp/)
