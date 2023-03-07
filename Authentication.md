## Authentication

Many operations require authentication or return additional information if you are authenticated. Additionally, you can make more requests per hour when you are authenticated.

SearQ API uses OAuth 2.0 token for user authorization and API authentication. Applications must be authorized and authenticated before they can fetch data.

## Get a new token

```sh
curl -X POST https://searq.org/api/tokens
```

```json
{
  "data": {
    "id": "88253d48-f3d4-4af9-9c02-712e8bcdd185",
    "type": "token",
    "attributes": {
      "key": "fs7CBy2gf2Qjb33Jw8cPKxWMh9ikRV6itta6",
      "expires_at": 1678294059
    }
  }
}
```

## Refresh token

```sh
curl -X POST -H "Authorization: Token fs7CBy2gf2Qjb33Jw8cPKxWMh9ikRV6itta6" https://searq.org/api/tokens/refresh
```

```json
{
  "data": {
    "id": "8ec9e342-44e6-4295-bdd4-49800bf8ce59",
    "type": "token",
    "attributes": {
      "key": "x6qRxmHn7GQ8UNQNYrzjGL42AetttcGrfLo5",
      "expires_at": 1678309829
    }
  }
}
```
