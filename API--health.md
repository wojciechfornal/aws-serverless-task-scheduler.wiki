# GET Check health

```shell
curl --location --request GET 'http://localhost:3000/health'
```

Expected output

```text
HTTP/1.1 200 OK
content-type: application/json; charset=utf-8
content-length: 15
Date: Mon, 02 Nov 2026 20:37:35 GMT
Connection: keep-alive
Keep-Alive: timeout=72
```

```json
{"status":"ok"}
```