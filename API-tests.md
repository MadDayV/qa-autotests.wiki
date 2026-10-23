# API tests

The client is `api/client.py`. It keeps a `requests` session and one method, `get(path)`. The method is an Allure step named `GET {path}` and logs the URL with the status code.

Base URL: `https://jsonplaceholder.typicode.com`. No token and no `.env`.

## Model

`models/post.py` maps a post and rejects extra fields:

| JSON | Python |
| --- | --- |
| `userId` | `user_id` |
| `id` | `id` |
| `title` | `title` |
| `body` | `body` |

A single post is checked with `Post.model_validate`. The list is checked with `TypeAdapter(list[Post])`.

`GET /posts/0` returns 404 and an empty object, so that test checks only the status code.
