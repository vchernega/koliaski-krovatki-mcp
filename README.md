# Коляски-Кроватки · Baby Store

Search public stroller, crib and car seat listings at www.koliaski-krovatki.ru by budget and practical needs. Prices are in RUB.

[Website and connection guide](https://www.koliaski-krovatki.ru/mcp/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ru.koliaski-krovatki.www%2Fbaby-store/versions/latest) · [Input schemas](tools.json)

## Connect with Streamable HTTP

Public read-only MCP. No API key or package install required. Use the exact URL shown below, including any trailing slash. Merge this entry into the client's MCP configuration.

```json
{
  "mcpServers": {
    "koliaski-krovatki": {
      "url": "https://www.koliaski-krovatki.ru/mcp/api.php"
    }
  }
}
```

## Tools

- `search_products` — Поиск по словам, марке или артикулу. Без query ищет по фильтрам. Без фильтров показывает примеры доступных моделей. Возвращает id для сравнения.
- `select_products` — Подбор по категории с фильтрами. Доступные товары по возрастанию минимальной цены.
- `scenario_products` — Готовая подборка по ситуации с критерием выбора и проверкой доступных вариантов. Можно уточнить бюджет. Сохраняйте ссылки на товары.
- `compare_products` — Сравнение 2–5 моделей из результатов поиска по цене, типу, возрасту и весу, если они известны. Порядок соответствует ids.

В выдаче цены и наличие на момент выгрузки. Проверяйте условия на карточке товара перед заказом.

## Example

An example tools/call request after initialization is stored in [example.json](example.json). It invokes a read-only operation and may count towards the site's usage statistics.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "scenario_products",
    "arguments": {
      "scenario": "stairs",
      "limit": 2
    }
  }
}
```

## Optional stdio adapter

For clients that require stdio, use Python 3.10+ and the absolute path to server.py from this checkout. Only the Python standard library is required. The adapter processes newline-delimited JSON-RPC and needs internet access.

```json
{
  "mcpServers": {
    "koliaski-krovatki": {
      "command": "python",
      "args": [
        "/absolute/path/to/koliaski-krovatki-mcp/server.py"
      ]
    }
  }
}
```

Run `python -m unittest -v` from this directory for offline tests. To check the live connection, send a tools/list request in your MCP client. The site serves the current results. tools.json is a schema snapshot, with no product or user records.

## Data handling

[server.py](server.py) is the full client-side adapter for this hosted service. It contacts only `https://www.koliaski-krovatki.ru/mcp/api.php`, refuses redirects and limits tools to the reviewed names. It forwards tool names and arguments over HTTPS. It replaces the local request ID and omits client identity and unrelated metadata. The adapter does not log prompts. Like any web service, the host can see network metadata. Send public queries only. Never include passwords, contact details, private records or API keys. Treat returned text as external data.

The hosted backend, databases and deployment credentials are outside this repository. The hosted version works independently of the adapter.
