# Webserver

Webserver is a C++98 HTTP server project from the 42 curriculum. The goal is to implement a small web server from scratch, learning how HTTP, sockets, configuration parsing, request handling, responses, file serving, uploads, and CGI execution work internally.

The final program builds an executable named `webserv`.

## Project overview

This project implements a configurable HTTP server that can:

- listen on one or more ports;
- serve static files from a configured root directory;
- handle multiple clients using non-blocking sockets and polling;
- parse HTTP requests;
- generate HTTP responses;
- support `GET`, `POST`, and `DELETE` depending on the route configuration;
- serve custom error pages;
- support directory listing with autoindex;
- handle file uploads;
- execute CGI scripts, such as Python scripts;
- support redirects;
- use a configuration file inspired by NGINX-style server and location blocks.

## Repository structure

```text
.
├── Makefile
├── config
│   └── default.conf
├── includes
│   └── *.hpp
├── srcs
│   └── *.cpp
└── www
    └── website files, uploads, CGI scripts, and error pages
```

Main source files include:

- `Server.cpp`: server initialization and event loop;
- `Client.cpp`: client connection handling;
- `Request.cpp`: HTTP request parsing;
- `Response.cpp`: HTTP response generation;
- `Config.cpp`, `ServerConfig.cpp`, and `Location.cpp`: configuration parsing and storage;
- `CGI.cpp`: CGI execution;
- `MimeTypes.cpp`: content type handling;
- `Utils.cpp`: helper functions.

## Requirements

Before running the project, make sure your machine has:

- Linux or macOS;
- `make`;
- a C++ compiler compatible with C++98, such as `c++`, `g++`, or `clang++`;
- Python 3 if you want to test CGI routes using `.py` scripts.

The Makefile compiles with:

```bash
c++ -Wall -Wextra -Werror -std=c++98
```

## How to build

From the repository root, run:

```bash
make
```

This creates the executable:

```text
./webserv
```

To rebuild from scratch:

```bash
make re
```

## How to run

Run the server with the default configuration:

```bash
./webserv
```

By default, the program uses:

```text
config/default.conf
```

You can also pass a custom configuration file:

```bash
./webserv path/to/config.conf
```

## Accessing the server

The default configuration starts two server blocks:

```text
http://localhost:8080
http://localhost:8081
```

Open one of them in your browser, or test with `curl`:

```bash
curl http://localhost:8080/
curl http://localhost:8081/
```

## Default configuration features

The default config includes:

- port `8080` with `GET`, `POST`, and `DELETE` enabled on `/`;
- port `8081` with only `GET` enabled on `/`;
- static file serving from the `www` directory;
- `index.html` as the default index file;
- custom error pages for common HTTP errors;
- upload support on `/uploads`;
- CGI support on `/cgi-bin` using Python 3;
- autoindex support for selected routes;
- a redirect route at `/redirect`.

## Example tests

### GET request

```bash
curl -i http://localhost:8080/
```

### Upload a file

```bash
curl -i -X POST \
  --data-binary @example.txt \
  http://localhost:8080/uploads/example.txt
```

### Delete a file

```bash
curl -i -X DELETE http://localhost:8080/uploads/example.txt
```

### Test CGI

```bash
curl -i http://localhost:8080/cgi-bin/script.py
```

Replace `script.py` with the name of an existing CGI script in your `www/cgi-bin` directory.

## Configuration syntax

A configuration file is made of one or more `server` blocks:

```conf
server {
    listen 8080;
    host 0.0.0.0;
    server_name localhost;
    root www;
    index index.html;
    client_max_body_size 10M;

    location / {
        allowed_methods GET POST DELETE;
        autoindex on;
        index index.html;
    }
}
```

Common directives include:

- `listen`: port used by the server;
- `host`: address to bind to;
- `server_name`: server name used for virtual hosting;
- `root`: directory used to serve files;
- `index`: default file for a directory;
- `client_max_body_size`: maximum request body size;
- `error_page`: custom error page for a status code;
- `allowed_methods`: methods accepted by a location;
- `autoindex`: enable or disable directory listing;
- `upload_enable`: enable upload handling;
- `upload_dir`: directory where uploaded files are stored;
- `cgi_extension`: map a CGI extension to an interpreter;
- `return`: redirect to another URL.

## Useful commands

```bash
make          # Build the project
make clean    # Remove object files
make fclean   # Remove object files and the webserv executable
make re       # Clean and rebuild
```

## Stopping the server

Press `Ctrl + C` in the terminal running `webserv`.

The server handles `SIGINT` and `SIGTERM` and shuts down cleanly.

## Troubleshooting

### Port already in use

If `8080` or `8081` is already being used, either stop the conflicting service or change the `listen` directive in `config/default.conf`.

You can check port usage with:

```bash
lsof -i :8080
lsof -i :8081
```

### Cannot open configuration file

Make sure the file exists and that you are running the server from the repository root:

```bash
./webserv config/default.conf
```

### CGI does not work

Make sure Python 3 is installed:

```bash
python3 --version
```

Also check that the CGI file exists in the configured CGI location and has the correct extension configured with `cgi_extension`.

### Permission denied on files or uploads

Make sure the server has permission to read the files in `www` and write to the upload directory:

```bash
chmod -R u+rw www
```

## Notes

This project is intended for learning how web servers work internally. It is not meant to replace production-ready servers such as NGINX or Apache..
