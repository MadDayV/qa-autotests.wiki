# Getting started

Run the commands from the repository root.

## Install

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
pip install -r requirements.txt
python -m playwright install chromium
```

macOS and Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium
```

Selenium uses the Google Chrome already installed on the machine. Selenium Manager downloads the matching ChromeDriver. `webdriver-manager` is not used.

## Run

```bash
pytest
```

On your own machine the browsers open, so you can watch Playwright and then Selenium. GitHub Actions sets `CI` and stays headless.

Hide the windows locally:

```powershell
$env:HEADED = "0"
pytest
```

Useful subsets:

```bash
pytest -m smoke
pytest tests/ui/playwright
pytest tests/ui/selenium
pytest tests/api
```

`pytest -m smoke` collects three tests: Playwright login, Selenium login, and `GET /posts/1` status 200. Everything else is marked `regression`. CI runs the full suite with no marker filter.

Each API call is written to the log, for example:

```text
GET https://jsonplaceholder.typicode.com/posts/1 -> 200
```
