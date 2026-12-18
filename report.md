# Отчет по ДЗ 5

Я нарешал на **8 баллов**

## 4. Готовый инструмент на localhost

- `initialize`: 
```shell
curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--data '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "curl-client",
      "version": "1.0"
    }
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 11:51:25 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
Сервер вернул версию протокола `2025-11-25`, то есть предложенную.
- `notifications/initialized`:
```shell
curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
HTTP/1.1 202 Accepted
date: Fri, 18 Dec 2026 12:00:33 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
Код 202 без тела, как и ожидалось.
- `tools/list`:
```shell
curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 12:05:15 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}%       
```
Из доступных инструментов только `ping`, у него пустой `properties` внутри `inputSchema`, то есть аргументы не нужны.
- `tools/call`:
```shell
curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 12:13:21 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}%               
```
Вызвал `ping` без аргументов, в результате вернуло `pong`.
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: На `properties`, который пустой. `required` не указан, то есть нет ни обязательных, ни необязательных аргументов.

## 6. Поиск аудитории на localhost

- Вывод тестов:
```shell
.venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
```shell
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}%              
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```shell
curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 13:11:18 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}%                 
```
Получили правильный результат ("Б-204").
```shell
curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 13:12:33 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}%        
```
Получили правильный результат (Клуб не найден).

## 8. Контейнер на ВМ

Использовал ВМ из ДЗ-4. Чтобы установить Docker, в группе безопасности добавил разрешающее правило для исходящего трафика. Порт MCP наружу не открывался: контейнер публикуется только на 127.0.0.1:8000 ВМ.
- Мои команды сборки и запуска:
```shell
docker build -t club-mcp .
docker run -d --name club-mcp --restart unless-stopped -p 127.0.0.1:8000:8000 club-mcp
```
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
```shell
yc-user@vm-test:~/mcp-starter$ docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES
1a977187c88e   club-mcp   "python server.py --…"   2 minutes ago   Up 2 minutes   127.0.0.1:8000->8000/tcp   club-mcp
yc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--data '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "curl-client",
      "version": "1.0"
    }
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:19:23 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","seryc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
HTTP/1.1 202 Accepted
date: Fri, 18 Dec 2026 14:19:37 GMT
server: uvicorn
content-type: application/json
content-length: 0

yc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:20:08 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":yc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \"lookup_club_roomOutput"}}]}}yc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:20:20 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}yc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/myc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:21:08 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}yc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000yc-user@vm-test:~/mcp-starter$ curl --include http://127.0.0.1:8000/mcp \
--header 'Content-Type: application/json' \
--header 'Accept: application/json, text/event-stream' \
--header 'MCP-Protocol-Version: 2025-11-25' \
--data '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:21:28 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}yc-user@vm-test:~/mcp-starter$ 
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
