# Reporting and CI

## Allure locally

`pytest.ini` sends results to `allure-results/`. That directory is gitignored.

```bash
allure serve allure-results
```

Open a Playwright test to play the `recording` attachment. Selenium tests have steps and no video.

## GitHub Actions

Workflow file: `.github/workflows/tests.yml`.

It runs on every push and pull request:

1. `ubuntu-latest`
2. Python 3.11
3. `pip install -r requirements.txt`
4. `python -m playwright install --with-deps chromium`
5. `pytest` with no marker filter
6. Upload `allure-results` as an artifact, including when the job fails

Open the run from the Actions tab:

https://github.com/MadDayV/qa-autotests/actions

A green check on the commit means all 20 tests passed. The artifact is at the bottom of the job page.

CI sets the `CI` environment variable, so both browsers stay headless. Locally they open unless you set `HEADED=0`.
