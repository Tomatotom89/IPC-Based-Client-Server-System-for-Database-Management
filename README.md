# IPC Database Server

A client-server application written in C that uses UNIX named pipes (FIFOs) for inter-process communication. The project demonstrates process synchronization, message passing, and database query handling in a Linux environment.

## Features

- Client-server architecture
- UNIX named pipes (FIFOs)
- Inter-process communication (IPC)
- Database query processing
- Shell scripts for building and running

## Requirements

- Linux
- GCC

## Build

```bash
cd scripts
./compile
```

## Run

Start the server:

```bash
cd scripts
./run_server
```

Run a client:

```bash
cd scripts
./run_client
```

## Concepts Demonstrated

- UNIX IPC
- Named pipes (FIFOs)
- Process synchronization
- Client-server architecture
- C systems programming
