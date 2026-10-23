# Test layout

```text
config.py                 sites, users, expected texts
conftest.py               API client fixture
api/client.py             requests session
models/post.py            Pydantic model
pages/playwright/         Playwright page objects
pages/selenium/           Selenium page objects
tests/ui/playwright/      the seven shop flows
tests/ui/selenium/        the same flows
tests/api/test_posts.py   JSONPlaceholder
```

Shared strings live in `config.py`: product name, error texts, checkout name and postal code. Tests do not contain locators.

## UI scenarios

Both UI folders contain the same cases.

| Test | Marker | Check |
| --- | --- | --- |
| Successful login | smoke | Inventory title is Products |
| Wrong password | regression | Credentials do not match |
| Empty password | regression | Password is required |
| Locked out user | regression | User has been locked out |
| Add backpack | regression | Badge is 1 and the cart shows Sauce Labs Backpack |
| Remove backpack | regression | Cart is empty and the badge is gone |
| Description | regression | Text contains `carry.allTheThings()` |
| Checkout | regression | Header is `Thank you for your order!` |

Wrong password and empty password are one parametrized test, so pytest collects eight UI tests per framework.

## API cases

| Test | Marker | Check |
| --- | --- | --- |
| `GET /posts/1` | smoke | Status 200 |
| Schema of `/posts/1` | regression | Pydantic `Post`, id and user id are 1 |
| `GET /posts` | regression | Status 200, every item matches `Post` |
| `GET /posts/0` | regression | Status 404 |

## Markers

Defined in `pytest.ini`:

* `smoke` is the short check above
* `regression` is the rest of the demo

`addopts` always writes Allure results to `allure-results/` and turns on INFO logs.
