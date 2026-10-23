# Page objects

Locators live only on the page classes. Playwright and Selenium each have their own pages under `pages/playwright` and `pages/selenium`.

| Page | Responsibility |
| --- | --- |
| `LoginPage` | Open the site, submit credentials, read the error |
| `InventoryPage` | Title, add the backpack, read its description, open the cart |
| `CartPage` | Item name, remove, start checkout |
| `CheckoutPage` | Customer form, finish, order header |

`BasePage` wraps open, click, fill, and waits. Those methods are Allure steps, and so are login, cart, and checkout actions.

## CSS

* `#user-name`, `#password`, `#login-button`
* `span.shopping_cart_badge` and the cart link
* Checkout fields `#first-name`, `#last-name`, `#postal-code`, plus `#checkout`, `#continue`, `#finish`

## XPath

* Inventory title: `//span[@class='title']`
* Login error: `//h3[@data-test='error']`
* Cart item name: `//div[@class='inventory_item_name']`
* Backpack description: `contains(@class,'inventory_item_name')` and `contains(@class,'inventory_item_desc')`
* Order header: `//h2[@class='complete-header']`

On the inventory page the class `inventory_item_name` has a trailing space, so an exact `@class` match misses it. The description locator uses `contains(@class, ...)`. On the cart page the class has no trailing space, so the exact match is correct.

Playwright records each UI test to `videos/` and attaches the `.webm` to the Allure result. The folder is gitignored. Selenium does not record video.
