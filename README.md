# Lab 4 - JSON Data Reception and Formatting

- **Author:** Elijah Heimsoth
- **Course:** Network Programming 3762
- **Date:** 03-20-2026

## Overview

This lab implements a UDP multicast client-server system for transmitting and receiving serialized JSON file metadata.

The client reads all files from a user-specified directory, splits each file into 500 KB chunks, computes SHA256 hashes for each chunk and the full file, stores the chunks to disk, and sends the file metadata as serialized JSON to a multicast group over UDP.

The server joins the multicast group, receives the serialized JSON strings, deserializes them back into structured JSON using cJSON, and displays the file metadata in a formatted output. The server handles both single JSON objects (one file per datagram) and JSON arrays (multiple files per datagram). Multiple servers can join the same multicast group to receive messages simultaneously.

## Building

### Linux

```bash
make            # Build both client and server
make client     # Build only the client
make server     # Build only the server
make clean      # Remove compiled binaries
```

### macOS (Homebrew OpenSSL)

```bash
make -f makefile-mac            # Build both client and server
make client -f makefile-mac     # Build only the client
make server -f makefile-mac     # Build only the server
make clean -f makefile-mac      # Remove compiled binaries
```

Compiled with `gcc -g -Wall` for debug symbols and all warnings enabled. Links against OpenSSL (`-lssl -lcrypto`) for SHA256 hashing (client only).

## Running

### 1. Start the server

```bash
./server <multicast_ip> <port>
```

Example:

```bash
./server 239.0.0.1 5000
```

- `multicast_ip` must be in the multicast range: 224.0.0.0-239.255.255.255
- `port` must be between 0 and 65535

The server joins the specified multicast group, then runs continuously until interrupted with Ctrl+C. Multiple servers can join the same group to receive messages simultaneously.

### 2. Start the client

```bash
./client <multicast_ip> <port> <directory_path>
```

Example:

```bash
./client 239.0.0.1 5000 Files
```

- `multicast_ip` must be in the multicast range: 224.0.0.0-239.255.255.255
- `port` must be between 0 and 65535
- `directory_path` must be an existing directory containing files to process

The client creates a `CHUNKS` subdirectory inside the provided directory (if it does not already exist), processes all regular files, sends the JSON metadata to the multicast group, and outputs the formatted JSON to stdout.

## JSON Structure

The JSON data sent from the client contains the following fields for each file:

```json
{
    "fileName": "IstanbulStreet.jpeg",
    "fileSize": 2926071,
    "numberOfChunks": 6,
    "chunk_hashes": [
        "bebd0ecde7f12b83868c8b27c33c5bf3143d416b604e723da36a05600d60380b",
        "c7de16a35c39d72996de0c5a5635e40f482c90ff4840222fb4ec7283039a2705",
        "68afaefc4c1ecd59661e9d60632ca4f5b5171b52e998232aa8af7becb21543ee",
        "ea8516e6da94bdbcd39829e1b0f88ac48a6157b18d24f722238e71647ffe63d3",
        "1827f2e214540bbc5ac5c77945253d4235e397efcfe7796e20ee79be85068592",
        "762cc2436e96df53f9ff875a648d02d94da384633c2c0f3746528fe1426b9464"
    ],
    "fullFileHash": "dcd49bdac16c1eee2dfdf340067741f5256d8e15d5b26963ac3277358930c75e"
}
```

## Example Output

### Client

```
========================SETUP========================
Socket created, destination set to 239.0.0.1:5000
Directory: Files
CHUNKS directory: Files/CHUNKS
=====================================================

Processing: IstanbulStreet.jpeg (2926071 bytes)
Sent to 239.0.0.1:5000:
=====================================================
{
        "fileName":     "IstanbulStreet.jpeg",
        "fileSize":     2926071,
        "numberOfChunks":       6,
        "chunk_hashes": ["bebd0ecde7f12b83868c8b27c33c5bf3143d416b604e723da36a05600d60380b", "c7de16a35c39d72996de0c5a5635e40f482c90ff4840222fb4ec7283039a2705", "68afaefc4c1ecd59661e9d60632ca4f5b5171b52e998232aa8af7becb21543ee", "ea8516e6da94bdbcd39829e1b0f88ac48a6157b18d24f722238e71647ffe63d3", "1827f2e214540bbc5ac5c77945253d4235e397efcfe7796e20ee79be85068592", "762cc2436e96df53f9ff875a648d02d94da384633c2c0f3746528fe1426b9464"],
        "fullFileHash": "dcd49bdac16c1eee2dfdf340067741f5256d8e15d5b26963ac3277358930c75e"
}
=====================================================

All files processed and sent.
```

### Server

```
========================SETUP========================
Socket created, joined multicast group 239.0.0.1 on port 5000...
=====================================================
Listening for incoming JSON data...

Received from 192.168.1.239:58762
=====================================================
{
        "fileName":     "IstanbulStreet.jpeg",
        "fileSize":     2926071,
        "numberOfChunks":       6,
        "chunk_hashes": ["bebd0ecde7f12b83868c8b27c33c5bf3143d416b604e723da36a05600d60380b", "c7de16a35c39d72996de0c5a5635e40f482c90ff4840222fb4ec7283039a2705", "68afaefc4c1ecd59661e9d60632ca4f5b5171b52e998232aa8af7becb21543ee", "ea8516e6da94bdbcd39829e1b0f88ac48a6157b18d24f722238e71647ffe63d3", "1827f2e214540bbc5ac5c77945253d4235e397efcfe7796e20ee79be85068592", "762cc2436e96df53f9ff875a648d02d94da384633c2c0f3746528fe1426b9464"],
        "fullFileHash": "dcd49bdac16c1eee2dfdf340067741f5256d8e15d5b26963ac3277358930c75e"
}
=====================================================
```

## Design

### Client (`client.c`)

The client orchestrates file processing and network transmission:

| Function | Purpose |
|---|---|
| `main()` | Validates arguments via `validateArguments()`, creates the UDP socket via `setupSocket()`, creates the `CHUNKS` subdirectory with `mkdir()`, then iterates the directory with `opendir()`/`readdir()`. For each regular file, calls `processFile()` to chunk, hash, and store the file. Serializes each file's JSON metadata with `cJSON_PrintUnformatted()` and sends it individually to the multicast group via `sendto()`. Prints formatted output and sleeps 500ms between sends. |

### Server (`server.c`)

The server receives and displays JSON file metadata:

| Function | Purpose |
|---|---|
| `main()` | Validates arguments via `validateArguments()`, creates and binds the UDP socket using `setupSocket()`, joins the multicast group via `joinMulticastGroup()`, then enters an infinite receive loop calling `recvfrom()`. For each received datagram, null-terminates the buffer, parses the JSON string with `cJSON_Parse()`, detects whether the root element is an array or object, and prints the formatted JSON using `cJSON_Print()`. |

### File Processing (`file_processing.c`)

The file processing module contains the core chunking and hashing logic:

| Function | Purpose |
|---|---|
| `processFile()` | Opens a file in binary mode, gets its size via `fstat()`, and initializes a full-file SHA256 context. Reads the file in 500 KB chunks in a loop: each chunk's bytes are fed to both the full-file SHA256 context and a per-chunk SHA256 computation via `computeSHA256()`. Each chunk is written to the `CHUNKS` directory using its hash as the filename. After all chunks are read, finalizes the full-file hash and returns a cJSON object with the file's metadata. |
| `computeSHA256()` | Wrapper around the OpenSSL EVP API that performs a complete SHA256 hash of a single buffer. Creates a digest context, initializes for SHA-256, feeds the data, finalizes, and returns the 32-byte hash. Returns 0 on success, -1 on error. |
| `hashToHex()` | Converts a 32-byte binary SHA256 hash into a 64-character lowercase hexadecimal string using `sprintf()` with `"%02x"` formatting. |

### Shared Utilities (`utils/utils.c`)

| Function | Purpose |
|---|---|
| `validateArguments()` | Validates command-line arguments shared by both client and server: checks argument count, validates IPv4 address format via `inet_pton()`, verifies the address is in the multicast range (224.0.0.0-239.255.255.255), validates the port number (numeric, 0-65535), and confirms the directory path exists and is a directory via `stat()` and `S_ISDIR()` (client only). Exits with an error message on any failure. |
| `setupSocket()` | Creates a UDP socket and configures the address structure. In server mode, sets `SO_REUSEADDR` and `SO_REUSEPORT`, binds to `INADDR_ANY`. In client mode, only sets family and port (caller provides IP via `inet_pton()`). |
| `joinMulticastGroup()` | Joins the UDP socket to a multicast group. Populates an `ip_mreq` structure with the multicast group address and `INADDR_ANY` for the local interface, then calls `setsockopt()` with `IP_ADD_MEMBERSHIP` to subscribe. Returns 0 on success, -1 on error. |

### Dual SHA256 Context Strategy

Rather than reading each file twice (once for per-chunk hashes, once for the full-file hash), the program maintains two simultaneous SHA256 contexts during a single read pass. The full-file context accumulates all bytes across every chunk, while separate per-chunk contexts are created and finalized for each 500 KB block. This approach processes each file in a single pass for efficiency.

### Libraries

- **cJSON** -- Lightweight JSON parser/generator for C. Used to build JSON metadata on the client and parse received JSON on the server.
- **OpenSSL EVP API** -- Provides the SHA256 hashing implementation via `EVP_DigestInit_ex()`, `EVP_DigestUpdate()`, and `EVP_DigestFinal_ex()`.

## Files

| File | Description |
|---|---|
| `client.c` | UDP multicast client: processes files, sends each file's JSON metadata individually |
| `server.c` | UDP multicast server: joins multicast group, receives JSON, parses, and displays formatted output |
| `file_processing.c` / `file_processing.h` | Core file chunking and SHA256 hashing logic |
| `cJSON.c` / `cJSON.h` | cJSON library for JSON serialization/deserialization |
| `utils/utils.c` / `utils/utils.h` | Shared argument validation, socket setup, and multicast join utilities |
| `makefile` | Build configuration for Linux |
| `makefile-mac` | Build configuration for macOS (Homebrew OpenSSL paths) |
| `Files/` | Test data directory containing sample image files |

## Due Date
[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/731At3ZP)
