# qa-autotests

Public demo of a Python test automation suite. It is a portfolio project, not a product.

The same SauceDemo shop flows run twice: once with Playwright and once with Selenium. API checks call JSONPlaceholder through `requests` and validate the JSON with Pydantic.

* Repository: https://github.com/MadDayV/qa-autotests
* Actions: https://github.com/MadDayV/qa-autotests/actions/workflows/tests.yml

## What is covered

| Area | Target | Tests |
| --- | --- | --- |
| UI | https://www.saucedemo.com | 8 Playwright + 8 Selenium |
| API | https://jsonplaceholder.typicode.com | 4 |
| Total | | 20 |

SauceDemo publishes `standard_user` and `locked_out_user` on its login page. The password is `secret_sauce`. JSONPlaceholder does not use an API key.

## Stack

* Python 3.11 in CI (the suite also runs on 3.13)
* pytest 9.1.1
* Playwright 1.64.0
* Selenium 4.51.0, driver resolved by Selenium Manager
* Pydantic 2.14.1
* requests 2.34.2
* Allure pytest 2.16.2
* GitHub Actions

## Read next

* [Getting started](Getting-started)
* [Test layout](Test-layout)
* [Page objects](Page-objects)
* [API tests](API-tests)
* [Reporting and CI](Reporting-and-CI)

## Author

David Madiyev, Almaty
