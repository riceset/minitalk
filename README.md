<h1 align="center">minitalk</h1>

<p align="center"><b><i>A client/server communication exercise using Unix signals and C.</i></b></p>

<p align="center"><img src="docs/assets/demo.png" alt="Actual client/server exchange between two local processes. The displayed PID is specific to this run." width="760"></p>

*Actual client/server exchange between two local processes. The displayed PID is specific to this run. Terminal transcript rendered as PNG.*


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

### Stop the server

Press Ctrl-C in the server terminal. Use the PID from your own freshly started process.

You can build the client or server individually with `make client` or `make server`. This is a 42 learning project demonstrating signal-based interprocess communication, not a general-purpose messaging protocol.
