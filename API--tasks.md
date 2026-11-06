# POST Create a task

## Success scenarios

### Standard success

> [!IMPORTANT]
> Set `remindAt` to some future date and follow the format `2026-11-10T18:00:00.000Z`

```shell
curl --location --request POST 'http://localhost:3000/tasks' \
--header 'Content-Type: application/json' \
--header 'Accept: */*' \
--data-raw '{
    "title": "New task title",
    "description": "",
    "remindAt": "2026-11-10T18:00:00.000Z"
}'
```

Expected output

```json
{
    "id": "01a19ff2-62b5-7b6b-abec-6896cff55172",
    "title": "New task title",
    "remindAt": "2026-11-10T18:00:00.000Z",
    "completed": false,
    "description": ""
}
```

## Failure scenarios

### Past reminder

```shell
curl --location --request POST 'http://localhost:3000/tasks' \
--header 'Content-Type: application/json' \
--header 'Accept: */*' \
--data-raw '{
    "title": "New task title",
    "description": "",
    "remindAt": "2026-01-10T18:00:00.000Z"
}'
```

Expected output

```json
{
    "requestId": "req-3",
    "status": 400,
    "title": "Invalid task input",
    "errors": [
        {
            "code": "FIELD_INVALID_VALUE",
            "field": "remindAt",
            "message": "Choose a future reminder time."
        }
    ]
}
```

GET All tasks

```shell
curl --location 'http://localhost:3000/tasks'
```

Expected output when there are no tasks

```json
[]
```

Expected output when there are some tasks

```json
[
    {
        "id": "46ed0dcf-aa2f-4536-9212-b44661b6769c",
        "title": "New task title",
        "remindAt": "2026-11-10T18:00:00.000Z",
        "completed": false
    },
    {
        "id": "d1f3b14d-d050-4287-830a-b68232acaab0",
        "title": "New task title",
        "remindAt": "2026-11-10T18:00:00.000Z",
        "completed": false
    },
    {
        "id": "117165eb-34cc-4db6-ab27-e664b4344947",
        "title": "New task title",
        "remindAt": "2026-11-10T18:00:00.000Z",
        "completed": false
    }
]
```

---

## TODO

- [ ] Mention other accepted reminder date and time formats
