# POST Create a task

## Success scenarios

### Standard success

> [!IMPORTANT]
> Set `remindAt` to some future date and follow the format `2026-11-10T18:00:00.000Z`

```shell
curl --location --request POST 'http://localhost:3000/tasks' \
--header 'User-Agent: Apidog/1.0.0 (https://apidog.com)' \
--header 'Content-Type: application/json' \
--header 'Accept: */*' \
--header 'Host: localhost:3000' \
--header 'Connection: keep-alive' \
--data-raw '{
    "title": "New task title",
    "description": "",
    "remindAt": "2026-11-10T18:00:00.000Z"
}'
```

Expected output

```text
{"id":"01a19ff2-62b5-7b6b-abec-6896cff55172","title":"New task title","remindAt":"2026-11-10T18:00:00.000Z","completed":false,"description":""}
```

---

## TODO

- [ ] Mention other accepted reminder date and time formats
