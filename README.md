<h1 align="center">minitalk</h1>

<p align="center"><b><i>A client/server communication exercise using Unix signals and C.</i></b></p>

## How it works

```mermaid
flowchart LR
  Client["Client: PID + message"] -->|"UNIX signals"| Server["Server: decode and display"]
```

The server prints its process ID. The client sends a message to that process using signals rather than a socket or pipe.

## Build

```sh
git clone https://github.com/riceset/minitalk.git
cd minitalk
git clone https://github.com/riceset/libft.git
make
```

## Usage

In the first terminal:

```sh
./server
```

Copy the PID printed by the server. In a second terminal, replace `SERVER_PID` with that PID:

```sh
./client SERVER_PID "Hello World"
```

The server receives and prints the message.

### Actual two-process test

Server terminal:

```text
$ ./server
83133
Hello from 42!
```

Client terminal:

```sh
$ ./client 83133 "Hello from 42!"
```

This is a captured run on macOS with both binaries built from the repository. The PID is from that run only; always use the PID of your own freshly started server, never the example number. Press Ctrl-C in the server terminal to stop it.

You can build the client or server individually with `make client` or `make server`. This is a 42 learning project demonstrating signal-based interprocess communication, not a general-purpose messaging protocol.
