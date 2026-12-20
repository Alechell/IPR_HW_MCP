# Отчёт по ДЗ 5. Свой инструмент для ассистента

Я нарешал на **10 баллов**.

## 4. Готовый инструмент на localhost

Я запустил исходный сервер на Mac из каталога `starter`. Во втором терминале отправил четыре запроса через `curl`.

```bash
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

### Согласование версии — `initialize`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"alexandr-client","version":"1.0"}}}'
```

Сервер вернул HTTP 200 и подтвердил предложенную версию MCP `2025-11-25`.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

### Готовность клиента — `notifications/initialized`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Уведомление отправил без `id`. Сервер подтвердил приём пустым ответом.

```text
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 17:45:43 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

### Список инструментов — `tools/list`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

HTTP 200 OK

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

В `inputSchema` у `ping` указан тип `object`. Поле `properties` пустое, а `required` отсутствует. Поэтому в `arguments` я передал пустой объект `{}`. Обязательное поле `result` относится к выходным данным.

### Вызов `ping` через `tools/call`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

## 6. Поиск аудитории на localhost

В `starter/tools.py` я сравниваю переданный идентификатор с полем `club_id` каждой записи из `SCHEDULE`. При совпадении возвращаю `room`. Если цикл закончился без совпадений, возвращаю строку «Клуб не найден». В `starter/server.py` я зарегистрировал функцию рядом с `ping`.

### Тесты

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Проверка регистрации

После перезапуска я повторил инициализацию и запрос `tools/list` из раздела 4. В ответе появился второй инструмент с обязательным строковым аргументом `club_id`.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

### Проверка регистра

Оба вызова вернули HTTP 200 и `isError: false`. Идентификаторы различаются регистром, поэтому только первый нашёлся в расписании.

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

## 8. Контейнер на ВМ

Я перенёс файлы в `~/starter` на ВМ в Yandex Cloud. Внутри контейнера сервер слушает `0.0.0.0:8000`. На ВМ я привязал порт только к `127.0.0.1`.

### `starter/Dockerfile`

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

### Сборка и запуск

```text
ubuntu@mcp-server:~/starter$ sudo docker build -t mcp-server .
Successfully built f8ed06180627
Successfully tagged mcp-server:latest
ubuntu@mcp-server:~/starter$ sudo docker run -d \
  --name mcp-server \
  -p 127.0.0.1:8000:8000 \
  mcp-server
fea8e48cc9c546b86225c024791a4fd6f00b5865015ce7dc856166e4c36f390b
ubuntu@mcp-server:~/starter$ curl http://127.0.0.1:8000/healthz
{"status":"ok"}
```

### Проверка в одном SSH-сеансе

```text
ubuntu@mcp-server:~/starter$ sudo docker ps
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS          PORTS                      NAMES
fea8e48cc9c5   mcp-server   "python server.py --…"   31 seconds ago   Up 31 seconds   127.0.0.1:8000->8000/tcp   mcp-server
```

В этом же терминале я повторил `initialize` (HTTP 200) и `notifications/initialized` (HTTP 202 без тела). Затем запросил список инструментов. Ниже привожу фрагмент ответа до места, где оборвалась запись терминала.

```text
ubuntu@mcp-server:~/starter$ curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:30:46 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"]…
```

В списке видны оба инструмента — `ping` и `lookup_club_room`. Я вызвал поиск для `orbit`.

```text
ubuntu@mcp-server:~/starter$ curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 19:30:54 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

Я использовал **OpenAI Codex CLI v0.179.0** на Mac. Через SSH-туннель я перенаправил локальный порт 18000 на порт 8000 ВМ. В команде ниже `VM_IP` обозначает публичный адрес ВМ.

```bash
ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 ubuntu@VM_IP
```

В другой вкладке я добавил сервер и запустил Codex.

```bash
codex mcp add club-schedule --url http://127.0.0.1:18000/mcp
codex mcp list
codex
```

Команда `/mcp` показала `club-schedule: connected (2 tools)`.

**Мой вопрос**

> Где встречается клуб с идентификатором orbit?

Codex выбрал `club-schedule.lookup_club_room` и запросил разрешение на вызов с аргументом `{"club_id":"orbit"}`.

![Запрос разрешения и аргумент вызова](screenshots/argument.png)

**Ответ Codex**

> Клуб orbit встречается в аудитории Б-204.

![Подключение, выполненный вызов и ответ Codex](screenshots/answer.png)

### Журнал вызовов Codex CLI

Из журнала сеанса `rollout-2026-12-20T22-51-49-01a29502-a812-7141-907f-8dd811627503.jsonl` я извлёк запись результата. На скриншотах выше видны имя инструмента, аргумент и ответ ассистента. В поле `output` ниже сохранён ответ сервера. Инструмент вернул `Б-204` без ошибки (`isError: false`).

```json
{
  "type": "function_call_output",
  "id": "fco_01a29504-9dd5-7701-9f35-d7b4b77775fa",
  "call_id": "call_6089bf89cb614c4db2ed231ed415ee66",
  "output": [
    {
      "type": "input_text",
      "text": "Script completed\nWall time 0.0 seconds\nOutput:\n"
    },
    {
      "type": "input_text",
      "text": "{\"content\":[{\"type\":\"text\",\"text\":\"Б-204\"}],\"structuredContent\":{\"result\":\"Б-204\"},\"isError\":false}"
    }
  ],
  "internal_chat_message_metadata_passthrough": {
    "turn_id": "01a29503-dc12-79d2-9574-9af46312772f",
    "create_time": 1797796437.461832
  }
}
```
