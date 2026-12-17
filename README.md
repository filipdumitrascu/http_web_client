# http_web_client

A command-line HTTP client in C++ for a REST API of an online library. It writes the HTTP requests
by hand over TCP sockets, keeps the session with a cookie, authenticates with a JWT, and exchanges
JSON with the server.

> The server was provided; this repository is the client.

## Commands

| Command | Request | What it does |
|---|---|---|
| `register` | `POST` | create an account |
| `login` | `POST` | log in; the server's `Set-Cookie` is kept for the session |
| `enter_library` | `GET` | get a JWT that grants access to the library |
| `get_books` | `GET` | list all books |
| `get_book` | `GET` | show one book by ID |
| `add_book` | `POST` | add a book |
| `delete_book` | `DELETE` | delete a book by ID |
| `logout` | `GET` | end the session |
| `exit` | | close the client |

## How it works

- **Requests built by hand:** request line, headers and body are written as text over a TCP
  socket, with `Cookie:` for the session and `Authorization: Bearer <token>` for the library.
- **Validation before sending:** each command's input (user names, book fields, IDs) is checked
  first, so an invalid command never reaches the server.
- **JSON:** request bodies are built and responses parsed with
  [nlohmann/json](https://github.com/nlohmann/json).
- **epoll on stdin and the socket:** after an invalid command the client goes straight back to
  reading input, instead of blocking on a response that will never come.
- **Responses:** the status code and JSON body are turned into a readable message for the user.

## Build and run

```bash
make
./client
```
