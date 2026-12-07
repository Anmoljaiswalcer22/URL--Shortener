# 🔗 URL Shortener

A lightweight, dependency-free URL shortening service built with **C++17** and **raw POSIX sockets**. The project implements an HTTP/1.1 server from scratch without relying on external networking libraries or web frameworks.

It demonstrates low-level network programming, concurrent request handling, thread safety, and efficient URL mapping.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![HTTP](https://img.shields.io/badge/HTTP-1.1-blue)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-lightgrey)
![Dependencies](https://img.shields.io/badge/External%20Dependencies-None-brightgreen)

## ✨ Features

- **Dependency-free HTTP server:** Implements HTTP/1.1 directly using POSIX sockets.
- **Concurrent request handling:** Uses a thread-per-connection architecture to handle multiple clients.
- **Thread-safe link store:** Protects shared URL mappings during concurrent access.
- **Consistent URL mapping:** The same original URL maps to the same short code.
- **Random short codes:** Generates 7-character Base62 codes using uppercase letters, lowercase letters, and digits.
- **Custom aliases:** Supports user-defined short codes for personalized links.
- **URL redirection:** Resolves shortened links to their original destinations.
- **Cross-platform support:** Designed for Linux and macOS.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| C++17 | Core application logic |
| POSIX sockets | TCP networking and client connections |
| HTTP/1.1 | Client-server communication |
| C++ multithreading | Concurrent connection handling |
| Thread synchronization | Safe access to shared URL mappings |
| Base62 | Compact, URL-friendly short codes |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Client / Browser] --> B[POSIX TCP Socket Server]
    B --> C[Thread per Connection]
    C --> D[HTTP Request Handling]
    D --> E[URL Shortening]
    D --> F[URL Resolution]
    E --> G[Base62 Code / Custom Alias]
    G --> H[Thread-Safe Link Store]
    F --> H
    H --> I[HTTP Response / Redirect]
    I --> A
```

## ⚙️ How It Works

1. A client connects to the HTTP server through a TCP socket.
2. The server handles the connection in a separate thread.
3. When a URL is submitted for shortening, the server checks its existing URL mappings.
4. If the URL already has a mapping, its existing short code can be reused. Otherwise, the service generates a 7-character Base62 code or uses a supplied custom alias.
5. The URL and its short code are associated in the thread-safe link store.
6. When a shortened URL is accessed, the server resolves the code and redirects the client to the original URL.

## 🚀 Getting Started

### Prerequisites

- Linux or macOS
- A C++17-compatible compiler such as GCC or Clang
- POSIX networking and threading support

### Build and Run

Clone the repository and navigate to the project directory. Compile the C++ source files with C++17 and threading support.

For example, if the application is contained in `main.cpp`:

```bash
g++ -std=c++17 -O2 -pthread main.cpp -o url-shortener
./url-shortener
```

If the project uses multiple source files or a build system, use its corresponding build command instead. Connect to the host and port configured by the server.

## 🔍 Example

Illustrative URL mappings (the host, port, and generated code are examples):

| Type | URL |
| --- | --- |
| Original URL | `https://example.com/articles/network-programming` |
| Generated short URL | `http://localhost:8080/aB3xY7z` |
| Custom alias | `http://localhost:8080/networking` |

Accessing a valid short link redirects the client to its associated original URL.

## 📚 Key Engineering Concepts

- Low-level TCP/IP socket programming
- HTTP request and response handling
- Multithreading and concurrent server architecture
- Thread synchronization and shared-state management
- Unique short-code generation and URL lookup
- Server-side URL redirection

## 🔮 Potential Future Enhancements

- Persistent storage for URL mappings
- Click analytics and usage statistics
- URL expiration and link management
- Rate limiting and abuse prevention
- Thread pool for improved scalability
- Docker support and automated testing

---

Built with C++17 to explore how HTTP servers, networking, and concurrent backend systems work under the hood.
