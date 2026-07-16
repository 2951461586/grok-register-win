# Development

## Setup

Runtime-only installation:

```bat
setup.bat
```

Development installation:

```bat
setup-dev.bat
```

`setup.bat --dev` is equivalent. Development requirements include the locked runtime dependencies plus pytest.

## Tests

```powershell
.venv\Scripts\python.exe -m pytest -q
node --test workers/temp-email-worker/test/otp.test.js
```

`pytest.ini` restricts collection to `tests/`. Root-level `test_token.py` and `test_endpoints.py` are live diagnostics and must not make network requests during pytest collection.

## Diagnostics

```powershell
.venv\Scripts\python.exe test_token.py --cpa-file data\cpa\xai-example.json
.venv\Scripts\python.exe test_endpoints.py --cpa-file data\cpa\xai-example.json
```

When `--cpa-file` is omitted, the newest `data/cpa/xai-*.json` is selected. Output must report only file name, endpoint, status and sanitized response text. Never print Token prefixes, decoded JWT payloads, SSO cookies or passwords.

## Verification Before Commit

```powershell
.venv\Scripts\python.exe -m compileall -q launcher.py grok_register_ttk.py panel lib tests
.venv\Scripts\python.exe -m pytest -q
node --test workers/temp-email-worker/test/otp.test.js
git diff --check
```
