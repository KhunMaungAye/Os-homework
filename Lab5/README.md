# Lab 5: HTTP Web Proxy Server

**Name:** Khun Maung Aye
**Student ID:** 6705140019
**Course:** 192-442 Server Operating System

A simple HTTP proxy server in Python that saves pages in a cache.

## Files

| File | Description |
|---|---|
| `ProxyServer.py` | Proxy server source code |
| `Lab05_Proxy_6705140019.pdf` | Report with the code and test screenshots |

## How to run

Start a web server in a folder with some test files:

```bash
python3 -m http.server 8081
```

Start the proxy in a second terminal:

```bash
python3 ProxyServer.py 127.0.0.1
```

Send a request through the proxy from a third terminal:

```bash
curl http://127.0.0.1:8888/127.0.0.1:8081/hello.txt
```

## Test result

I requested `hello.txt` and `cat.png` twice each. The first request was fetched from the web server, and the second was read from the cache.
