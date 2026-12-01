# Security

Where Kal Kitna stands today, and how it would grow safely.

*Last reviewed: December 2026.*

This page is honest about two things: what is built, and what is only designed. Items marked **Built** exist in the code today. Items marked **Planned** are designs with example code that is not wired into the app yet.

The Python examples were run against the real `create_app` (with the same stand-in model the tests use) before they were added here, and all of them passed. The SQL, Docker and CI examples are standard patterns that were not run here. The CI files were checked for valid YAML.

## At a glance

| Area | Status | Note |
|---|---|---|
| Input validation (positive numbers, cost below price, goodwill 0 to 2) | Built | Bad requests get a clear 404 or 422 |
| Fixed response shapes | Built | Every data endpoint uses a response model |
| Container runs as a non-root user, with a health check | Built | Slim base image |
| Public image holds only demo data and the Lab summary | Built | Licensed rows never ship |
| Lab report holds only aggregates | Built | A test checks this |
| Model loads from a LightGBM text file, not a pickle | Built | Nothing can execute when the model loads |
| Secrets out of git | Built | `.env` and `kaggle.json` are ignored, and `.dockerignore` keeps data, tests and docs out of the image |
| CI: lint, format, tests, pipeline check | Built | The CI token is read-only |
| No accounts, no personal data on the server | Built | Plans live on the user's own device |
| Security headers | Planned, Phase 1 | |
| Rate limits and a request size cap | Planned, Phase 1 | |
| Dependency, secret and image scanning | Planned, Phase 1 | |
| Sign-in and per-shop isolation | Planned, Phase 2 | |
| Model file integrity checks | Planned, Phase 3 | |
| Drift and data-quality monitoring | Designed, Phase 3 | |

## What I found when I reviewed the code

This is a review of the public demo at the time of writing. None of it exposes private data today, because all of the data is simulated. It matters the day a real shop is involved.

1. **There is no sign-in, by design.** Every endpoint is open. Phase 2 fixes this.
2. **There are no rate limits.** Each `/order` call runs a model prediction (median 24.9 ms on a laptop), and `/series` predicts a whole series. One client in a loop could slow down a small instance.
3. **There are no security headers.** Responses carry no content security policy, no `X-Content-Type-Options` and no clickjacking protection. A policy has to allow inline scripts and styles for now, because every page has some.
4. **Two third-party assets load without integrity checks.** The Tabler icon stylesheet comes from jsDelivr, pinned to version 3.19.0 but without a Subresource Integrity hash. The fonts come from Google Fonts. Self-hosting both removes the dependency, and also helps the app work offline.
5. **`/docs` and `/openapi.json` are public.** That is useful for a demo, and should be switched off in a real production setup.
6. **Error messages repeat the input**, for example "Unknown family: ...". They are JSON, so they are not a cross-site scripting risk, but user input should be escaped before it goes into logs.
7. **The front end uses `innerHTML` on 126 lines.** I spot-checked the places that show text a user types (supplier and shop names), and they use the escape helper. A full pass over the rest is worth doing.
8. **Supplier phone numbers and prices sit in the browser's localStorage.** That is fine for a demo on one device. Sign-in tokens must never go there, because any injected script could read them.
9. **One known vulnerability in the locked dependencies.** `pip-audit` on today's locked runtime packages reports `opentelemetry-api` 1.45.1 (CVE-2026-126360), fixed in 1.45.2. It arrives through FastAPI. Running `uv lock --upgrade-package opentelemetry-api` and then the tests should fix it. Phase 1 adds a scan that catches this automatically.
10. **Static analysis is clean.** Ruff's security rules (`S`, taken from the bandit tool) report nothing on `src` and `tests`.

## Threat model

| What needs protecting | Who might go after it | How | Main defence |
|---|---|---|---|
| A shop's sales and prices | A competitor, or another shop on the platform | Changing `store_nbr` in a request to read someone else's data | A per-shop token, a store check on every route, and row-level security in the database (Phase 2) |
| Supplier names and phone numbers | Scammers | A shared device, or a leaked backup | Store as little as possible, encrypt at rest, keep phone numbers out of logs |
| Sign-in codes (OTP) | Someone guessing codes or flooding SMS | Brute force, SMS pumping | Hashed codes, five tries, five-minute expiry, limits per phone and per address |
| The service staying up | Anyone with a script | Request floods, huge bodies | Rate limits, a body size cap, autoscaling behind a gateway |
| The model files | Anyone who can write to storage or the build | Swapping in a modified model | A hash manifest checked at startup, signed releases, read-only storage for the API |
| The training data and its licence | An accidental leak | Licensed rows ending up in the public image | Already handled: `.dockerignore`, a demo-only image, an aggregate-only Lab report |
| The build pipeline | A malicious dependency or action | Supply-chain compromise | Locked dependencies, Dependabot, `pip-audit`, pinned actions, a read-only CI token |
| The data used for retraining | Bad or tampered sales data | Poisoned records, shifted data | A data-quality gate, a drift score, human review of flagged rows |

## Phase 1: harden what exists

None of this needs accounts. Each piece is small, and together they close findings 2 to 9 above.

All four middleware pieces below were tested together on the real `create_app`. Added in this order, the headers wrap every response, including the 413 and 429 errors.

```python
def harden(app: FastAPI) -> FastAPI:
    app.add_middleware(MaxBodySize, max_bytes=16_384)
    add_rate_limit(app, per_minute=120)
    add_cors(app)
    add_security_headers(
        app
    )  # added last, so it is outermost and every response gets the headers
    return app
```

### 1.1 Security headers

These stop the browser from guessing file types, framing the app inside another site, or loading scripts from places it should not. I loaded the front door, both app layouts, both Lab layouts and the Swagger page in Chromium with these headers on: no policy violations. The test machine could not reach Google Fonts or jsDelivr, so I could not watch those two load, but the policy allows exactly those hosts.

```python
from fastapi import FastAPI, Request

CSP = "; ".join(
    [
        "default-src 'self'",
        # The pages still use inline <script> and <style>, so 'unsafe-inline' is needed
        # until they move into files and use nonces.
        "script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net",
        "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdn.jsdelivr.net",
        "font-src 'self' https://fonts.gstatic.com https://cdn.jsdelivr.net",
        "img-src 'self' data: https://fastapi.tiangolo.com",
        "connect-src 'self'",
        "object-src 'none'",
        "base-uri 'self'",
        "form-action 'self'",
        "frame-ancestors 'none'",
    ]
)

SECURITY_HEADERS = {
    "Content-Security-Policy": CSP,
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "Referrer-Policy": "strict-origin-when-cross-origin",
    "Permissions-Policy": "camera=(), microphone=(), geolocation=()",
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
}


def add_security_headers(app: FastAPI) -> None:
    @app.middleware("http")
    async def security_headers(request: Request, call_next):
        response = await call_next(request)
        for name, value in SECURITY_HEADERS.items():
            response.headers.setdefault(name, value)
        return response
```

To remove `'unsafe-inline'` later, move the inline scripts and styles into files, or give each response a random nonce.

### 1.2 CORS allow-list

With nothing set, no other website can read the API from a browser.

```python
import os

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware


def add_cors(app: FastAPI) -> None:
    """Allow only the origins listed in KAL_KITNA_CORS_ORIGINS (comma separated).

    With nothing set, no cross-origin site can read the API from a browser.
    """
    raw = os.environ.get("KAL_KITNA_CORS_ORIGINS", "")
    origins = [o.strip() for o in raw.split(",") if o.strip()]
    if not origins:
        return
    app.add_middleware(
        CORSMiddleware,
        allow_origins=origins,
        allow_methods=["GET", "POST"],
        allow_headers=["Authorization", "Content-Type"],
        allow_credentials=False,
        max_age=600,
    )
```

### 1.3 Rate limits

```python
from fastapi import FastAPI
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.middleware import SlowAPIMiddleware
from slowapi.util import get_remote_address


def add_rate_limit(
    app: FastAPI, per_minute: int = 120, storage_uri: str = "memory://"
) -> None:
    """Limit each client address. Use storage_uri="redis://..." once there is more than one instance."""
    limiter = Limiter(
        key_func=get_remote_address,
        default_limits=[f"{per_minute}/minute"],
        storage_uri=storage_uri,
    )
    app.state.limiter = limiter
    app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)
    app.add_middleware(SlowAPIMiddleware)
```

Behind a proxy such as Render, every request appears to come from the proxy's address, so one shared limit would hit everyone. Start uvicorn with `--proxy-headers --forwarded-allow-ips <your proxy's address>` so the real client address is used, and only trust those headers from your own proxy. With more than one instance, move the counters to Redis.

### 1.4 Request size cap

The only JSON the API accepts is the small `/order` body, so a 16 KB cap is generous. This version also catches bodies sent in chunks, which a simple `Content-Length` check misses.

```python
_BODY = b'{"detail":"Request body too large"}'
_START = {
    "type": "http.response.start",
    "status": 413,
    "headers": [
        (b"content-type", b"application/json"),
        (b"content-length", str(len(_BODY)).encode()),
    ],
}


class MaxBodySize:
    """Answer 413 to request bodies over max_bytes, including ones sent in chunks."""

    def __init__(self, app, max_bytes: int = 16_384):
        self.app = app
        self.max_bytes = max_bytes

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return
        declared = dict(scope["headers"]).get(b"content-length")
        if declared and int(declared) > self.max_bytes:
            await send(_START)
            await send({"type": "http.response.body", "body": _BODY})
            return

        received, too_large = 0, False

        async def limited_receive():
            nonlocal received, too_large
            message = await receive()
            if message["type"] == "http.request":
                received += len(message.get("body", b""))
                if received > self.max_bytes:
                    too_large = True  # stop feeding the app: it sees an empty body
                    return {"type": "http.request", "body": b"", "more_body": False}
            return message

        async def guarded_send(message):
            if not too_large:
                await send(message)
            elif message["type"] == "http.response.start":
                await send(_START)
            elif not message.get("more_body"):
                await send({"type": "http.response.body", "body": _BODY})

        await self.app(scope, limited_receive, guarded_send)
```

### 1.5 Switch the docs off in production

The public demo keeps `/docs` on so recruiters can try the API. A real deployment should not.

```python
IS_PRODUCTION = os.environ.get("KAL_KITNA_ENV") == "production"

app = FastAPI(
    title="Kal Kitna",
    description="How much perishable stock to order tomorrow.",
    version="1.3.0",
    docs_url=None if IS_PRODUCTION else "/docs",
    redoc_url=None,
    openapi_url=None if IS_PRODUCTION else "/openapi.json",
)
```

### 1.6 Catch problems automatically

**Dependabot** opens pull requests for outdated packages, base images and GitHub Actions. Save as `.github/dependabot.yml`.

```yaml
version: 2
updates:
  - package-ecosystem: "uv"
    directory: "/"
    schedule:
      interval: "weekly"
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
```

**A security workflow** checks dependencies for known vulnerabilities, scans the history for secrets, and runs CodeQL. Save as `.github/workflows/security.yml`. The weekly schedule matters, because new vulnerabilities are found without any code change. Pin each action to a commit hash once Dependabot is running, so a moved tag cannot change what runs.

```yaml
name: Security

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 3 * * 1" # weekly: new vulnerabilities are found without any code change

permissions:
  contents: read

jobs:
  dependencies:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v6
        with:
          version: "0.13.6"
      - name: Export the locked runtime dependencies
        run: uv export --locked --no-dev --no-hashes -o requirements.txt
      - name: Check them for known vulnerabilities
        run: uvx pip-audit -r requirements.txt --no-deps --disable-pip

  secrets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  codeql:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v4
        with:
          languages: python, javascript-typescript
      - uses: github/codeql-action/analyze@v4
```

**Pre-commit** can stop a secret before it is ever committed. Add these to `.pre-commit-config.yaml`.

```yaml
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: detect-private-key

  - repo: https://github.com/gitleaks/gitleaks
    rev: vX.Y.Z # replace with the latest gitleaks release
    hooks:
      - id: gitleaks
```

**Ruff's security rules** are bandit's checks, built into the linter you already run. They found nothing on today's code, so turning them on costs nothing. Add to `pyproject.toml`.

```toml
[tool.ruff.lint]
extend-select = ["S"]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101"] # assert is how tests work
```

Also switch on GitHub's **secret scanning with push protection** and **private vulnerability reporting** in the repository settings.

### 1.7 Harden the container

The image already runs as a non-root user. Two more steps: pin the base image by digest so it cannot change underneath you, and run it with fewer privileges.

```dockerfile
# Look the digest up with: docker buildx imagetools inspect python:3.11-slim
FROM python:3.11-slim@sha256:<digest>
```

```bash
docker run -d --name kal-kitna -p 8000:8000 \
  --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --pids-limit 100 --memory 512m \
  kal-kitna:dev
```

Scan the built image for known vulnerabilities with `trivy image kal-kitna:dev --severity HIGH,CRITICAL --exit-code 1`.

### 1.8 Third-party assets

Best: download the Poppins font files and the Tabler icon font, serve them from `/static`, and drop the two external hosts from the content security policy. If the icons stay on a CDN, add an integrity hash.

```html
<link rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@3.19.0/dist/tabler-icons.min.css"
      integrity="sha384-..." crossorigin="anonymous">
```

Make the hash with `curl -s <the URL> | openssl dgst -sha384 -binary | openssl base64 -A`, and put `sha384-` in front of the result.

## Phase 2: accounts and many shops

This is where Kal Kitna stops being a demo. The goal is simple: a shop can only ever see its own data.

### 2.1 Phone sign-in with a one-time code

Shop owners already live on their phones, so a one-time code by SMS suits them better than a password. The code is stored only as a keyed hash, expires after five minutes, allows five tries and works once. In India, SMS goes through DLT-registered templates, so plan for that. Also limit how often one phone number, and one address, can ask for a code, so the SMS bill cannot be pumped up. And answer the same way whether or not the number is known.

```python
import hashlib
import hmac
import secrets
import time
from dataclasses import dataclass

OTP_TTL_SECONDS = 300
MAX_ATTEMPTS = 5


@dataclass
class _Pending:
    digest: bytes
    expires: float
    attempts: int = 0


_pending: dict[str, _Pending] = {}  # in production: Redis, with a TTL on each key


def _digest(key: bytes, phone: str, otp: str) -> bytes:
    return hmac.new(key, f"{phone}:{otp}".encode(), hashlib.sha256).digest()


def start_login(phone: str, key: bytes, now=time.time) -> str:
    """Make a 6-digit code. Hand it to the SMS provider; never log it or return it from the API."""
    otp = f"{secrets.randbelow(10**6):06d}"
    _pending[phone] = _Pending(_digest(key, phone, otp), now() + OTP_TTL_SECONDS)
    return otp


def finish_login(phone: str, otp: str, key: bytes, now=time.time) -> bool:
    pending = _pending.get(phone)
    if pending is None or now() > pending.expires:
        _pending.pop(phone, None)
        return False
    pending.attempts += 1
    if pending.attempts > MAX_ATTEMPTS:
        _pending.pop(phone, None)
        return False
    if hmac.compare_digest(pending.digest, _digest(key, phone, otp)):
        del _pending[phone]  # one use only
        return True
    return False
```

### 2.2 Tokens, and a store check on every route

After sign-in, the API issues a short-lived signed token that lists the shop's stores. Every route checks it. This is the single most important defence against one shop reading another's data (OWASP calls it broken object level authorization). A store that is not yours returns 404, so ids are not revealed. I tested this with a small app that has the same route shapes as the real one, and with a missing token, a wrong store, a tampered token, a token signed with another key, an expired token and an `alg: none` token.

```python
import os
import time
from dataclasses import dataclass
from typing import Annotated

import jwt
from fastapi import Depends, HTTPException
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer

ALGORITHM = "HS256"
ISSUER = "kal-kitna"
ACCESS_TTL_SECONDS = 15 * 60

bearer = HTTPBearer(auto_error=False)


@dataclass(frozen=True)
class Shop:
    id: str
    stores: frozenset[int]
    role: str  # "owner" or "staff"


def _secret() -> str:
    # 32+ random bytes, from the host's secret store, never from the repo
    return os.environ["KAL_KITNA_JWT_SECRET"]


def issue_token(shop: Shop) -> str:
    now = int(time.time())
    claims = {
        "sub": shop.id,
        "stores": sorted(shop.stores),
        "role": shop.role,
        "iss": ISSUER,
        "iat": now,
        "exp": now + ACCESS_TTL_SECONDS,
    }
    return jwt.encode(claims, _secret(), algorithm=ALGORITHM)


def current_shop(
    creds: Annotated[HTTPAuthorizationCredentials | None, Depends(bearer)],
) -> Shop:
    unauthorised = HTTPException(
        status_code=401,
        detail="Sign in again",
        headers={"WWW-Authenticate": "Bearer"},
    )
    if creds is None:
        raise unauthorised
    try:
        claims = jwt.decode(
            creds.credentials,
            _secret(),
            algorithms=[ALGORITHM],  # never accept the algorithm named in the token
            issuer=ISSUER,
            options={"require": ["exp", "iat", "sub"]},
        )
    except jwt.PyJWTError:
        raise unauthorised from None
    return Shop(claims["sub"], frozenset(claims["stores"]), claims["role"])


def check_store(shop: Shop, store_nbr: int) -> None:
    """A shop may only read its own stores. Answer 404, so other shops' ids are not revealed."""
    if store_nbr not in shop.stores:
        raise HTTPException(status_code=404, detail=f"No data for store {store_nbr}")


def store_guard(store_nbr: int, shop: Annotated[Shop, Depends(current_shop)]) -> Shop:
    """Dependency for routes that take ?store_nbr=..."""
    check_store(shop, store_nbr)
    return shop


def require_role(role: str):
    def dependency(shop: Annotated[Shop, Depends(current_shop)]) -> Shop:
        if shop.role != role:
            raise HTTPException(status_code=403, detail="Not allowed")
        return shop

    return dependency
```

Wiring it into the real routes would look like this:

```python
@app.get(
    "/forecast", response_model=Recommendation, dependencies=[Depends(store_guard)]
)
def forecast(store_nbr: Annotated[int, Query(gt=0)], family: str, date: Date): ...


@app.post("/order", response_model=Recommendation)
def order(req: OrderRequest, shop: Annotated[Shop, Depends(current_shop)]):
    check_store(shop, req.store_nbr)
    ...
```

Keep the access token in memory, and send a longer-lived refresh token as an `HttpOnly; Secure; SameSite=Strict` cookie that rotates on every use. Switch to RS256 (a key pair) once more than one service needs to verify tokens.

### 2.3 Isolation in the database

A bug in one query should not leak another shop's data. Row-level security makes the database enforce the rule itself. This SQL was not run here.

```sql
CREATE TABLE sales (
  shop_id   uuid    NOT NULL,
  store_nbr int     NOT NULL,
  family    text    NOT NULL,
  day       date    NOT NULL,
  units     numeric NOT NULL CHECK (units >= 0),
  PRIMARY KEY (shop_id, store_nbr, family, day)
);

ALTER TABLE sales ENABLE ROW LEVEL SECURITY;
ALTER TABLE sales FORCE ROW LEVEL SECURITY;

CREATE POLICY shop_isolation ON sales
  USING      (shop_id = current_setting('app.shop_id', true)::uuid)
  WITH CHECK (shop_id = current_setting('app.shop_id', true)::uuid);
-- The app connects as a role that is not a superuser and does not own the table.
```

Set the shop for each request, inside its transaction, and always pass values as parameters, never by building SQL strings.

```python
with conn.transaction():
    conn.execute("SELECT set_config('app.shop_id', %s, true)", (shop.id,))
    rows = conn.execute(
        "SELECT day, units FROM sales WHERE store_nbr = %s AND family = %s",
        (store_nbr, family),
    ).fetchall()
```

### 2.4 An audit trail

When something goes wrong, you need to know who did what. Log one JSON line per sensitive action. Never log phone numbers, tokens or codes.

```python
import json
import logging
import time

log = logging.getLogger("kal_kitna.audit")


def audit(event: str, shop_id: str, **fields) -> None:
    """One JSON line per sensitive action. Never put phone numbers, tokens or OTPs in here."""
    line = {"ts": round(time.time(), 3), "event": event, "shop": shop_id, **fields}
    log.info(json.dumps(line, separators=(",", ":")))
```

### 2.5 Privacy

India's Digital Personal Data Protection Act, 2023 asks for clear consent, using data only for the stated purpose, and letting people have their data deleted. Get qualified advice before real shops sign up, and plan a "delete my shop" action from the start.

The demo's Nearby tab is the feature that most needs care. With real shops, it would share one shop's demand with its neighbours. The safe version needs opt-in, shares only a pooled number, and stays silent when too few shops take part.

```python
from statistics import median

MIN_SHOPS = 5


def neighbourhood_trend(
    weekly_change: dict[int, float], opted_in: set[int], k: int = MIN_SHOPS
) -> float | None:
    """Neighbourhood milk trend, shared only if enough shops opted in.

    Returns one pooled number, never a per-shop row, and None when the group is too small.
    """
    pooled = [change for shop, change in weekly_change.items() if shop in opted_in]
    if len(pooled) < k:
        return None
    return median(pooled)
```

### 2.6 WhatsApp

Today the app opens a `wa.me` link and the owner taps send. That is the safest design: no credentials to protect, and nothing is sent without a person. If it later moves to the WhatsApp Business API, every webhook call must be checked, because anyone can post to a public URL. This is tested, including through a FastAPI endpoint.

```python
import hashlib
import hmac


def verify_signature(app_secret: str, raw_body: bytes, header: str | None) -> bool:
    """Check the X-Hub-Signature-256 header WhatsApp (Meta) puts on every webhook call."""
    if not header or not header.startswith("sha256="):
        return False
    expected = hmac.new(app_secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, header.removeprefix("sha256="))
```

```python
@app.post("/webhook")
async def webhook(request: Request):
    raw = (
        await request.body()
    )  # the signature covers the raw bytes, so check before parsing
    if not verify_signature(
        APP_SECRET, raw, request.headers.get("x-hub-signature-256")
    ):
        raise HTTPException(status_code=403, detail="Bad signature")
    ...
```

## Phase 3: scaling safely

Scaling out is safe when the API holds no state of its own, so any container can answer any request. The state lives in a small number of well-guarded places.

```mermaid
flowchart LR
  U["Shop owner's phone"] --> E["CDN and firewall<br/>HTTPS, bot rules"]
  E --> G["API gateway<br/>rate limits, token check"]
  G --> A1["FastAPI container"]
  G --> A2["FastAPI container"]
  A1 --> DB[("Postgres<br/>row-level security")]
  A2 --> DB
  A1 --> R[("Redis<br/>rate limits, OTP codes")]
  A1 --> M["Model store<br/>versioned, hash-checked"]
  J["Nightly forecast job"] --> M
  J --> DB
  S["Secrets manager"] -.-> A1
  S -.-> A2
  A1 --> L["Logs and alerts<br/>no personal data"]
```

- **Nightly forecasts as a batch job.** Shops order once a day, so computing tomorrow's numbers overnight is cheaper and easier to protect than predicting on every tap.
- **Secrets live in a secrets manager**, never in the image or the repository, and they rotate.
- **Network rules.** Only the gateway is public. The database and Redis accept connections from the API alone.
- **Data stays in India**, with encrypted backups, tested restores and a retention window.

### 3.1 Model integrity

The model is the product. If someone swaps the file, the app quietly gives wrong orders. Write a hash manifest when the bundle is exported, and check it before loading. This ran against the real demo bundle: a clean bundle passes, and a changed file or an extra file fails.

```python
import hashlib
import json
from pathlib import Path

MANIFEST = "MANIFEST.json"


def _sha256(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(1 << 20), b""):
            digest.update(chunk)
    return digest.hexdigest()


def _files(folder: Path) -> list[Path]:
    return sorted(p for p in folder.iterdir() if p.is_file() and p.name != MANIFEST)


def write_manifest(folder: Path) -> None:
    """Run at export time, right after the model bundle is written."""
    hashes = {p.name: _sha256(p) for p in _files(folder)}
    (folder / MANIFEST).write_text(json.dumps(hashes, indent=2))


def verify_manifest(folder: Path) -> None:
    """Run at startup, before the model is loaded."""
    expected = json.loads((folder / MANIFEST).read_text())
    actual = {p.name: _sha256(p) for p in _files(folder)}
    if actual != expected:
        names = actual.keys() | expected.keys()
        changed = sorted(n for n in names if actual.get(n) != expected.get(n))
        raise RuntimeError(f"Model bundle failed its integrity check: {changed}")
```

It plugs in at the top of `load_artifacts`: call `verify_manifest(folder)` before `lgb.Booster(...)`. A hash proves the files match the manifest, so keep the manifest somewhere the API cannot write, and sign releases (for example with cosign) so the manifest itself can be trusted. The API should only ever have read access to the model store.

### 3.2 A gate on incoming data, and a drift alarm

The retraining data can be attacked or can just go wrong. Hold back odd rows for review before they reach the model. Then watch whether live data still looks like the training data. The Population Stability Index (PSI) compares the two. Below 0.1 means little change, 0.1 to 0.2 means keep watching, and above 0.2 means the data has shifted. One possible rule is to retrain, or at least review, when a top feature stays above 0.2 for several days in a row. This is the designed drift monitor, written as running code.

```python
import numpy as np
import pandas as pd


def flag_suspect_sales(df: pd.DataFrame, max_ratio: float = 10.0) -> pd.DataFrame:
    """Rows to hold back for review before they reach the model or a retrain."""
    typical = df.groupby(["store_nbr", "family"])["sales"].transform("median")
    suspect = (
        df["sales"].isna()
        | (df["sales"] < 0)
        | df.duplicated(["store_nbr", "family", "date"], keep=False)
        | ((typical > 0) & (df["sales"] > max_ratio * typical))
    )
    return df[suspect]


def psi(expected: np.ndarray, actual: np.ndarray, bins: int = 10) -> float:
    """Population Stability Index. Rule of thumb: above 0.2 means the data has shifted."""
    edges = np.unique(np.quantile(expected, np.linspace(0, 1, bins + 1)))
    edges[0], edges[-1] = -np.inf, np.inf
    e = np.histogram(expected, edges)[0] / len(expected)
    a = np.histogram(actual, edges)[0] / len(actual)
    e, a = np.clip(e, 1e-6, None), np.clip(a, 1e-6, None)
    return float(np.sum((a - e) * np.log(a / e)))
```

### 3.3 Releasing safely

- Roll a new model out to a small share of traffic first, and roll back automatically if errors or latency get worse. Today's measured baseline is a median of 24.9 ms and 95% under 29.2 ms on a laptop, so use your own measured numbers on the real platform.
- Keep the previous model bundle, and show the model version in `/health` so it is always clear which one is serving.
- Do not expose the MLflow tracking server to the internet. Put it behind a VPN or an authenticating proxy.
- Alert on spikes in 401, 403 and 429 responses, and on any sudden change in forecast error.
- Write a short runbook: how to revoke tokens, rotate secrets, restore from backup, and who to tell.

## OWASP API Security Top 10 (2023), mapped

| Risk | Where it shows up in Kal Kitna | Defence |
|---|---|---|
| API1 Broken object level authorization | Changing `store_nbr` | Store check on every route (2.2) and row-level security (2.3) |
| API2 Broken authentication | Guessing sign-in codes | One-time codes with limits (2.1), short-lived signed tokens (2.2) |
| API3 Broken object property level authorization | Over-sharing fields | Fixed response models (built) |
| API4 Unrestricted resource consumption | Floods, huge bodies | Rate limits (1.3), size cap (1.4) |
| API5 Broken function level authorization | Staff doing owner actions | Role check (2.2) |
| API6 Unrestricted access to sensitive business flows | SMS pumping | Limits per phone and address (2.1) |
| API7 Server-side request forgery | The API fetching a user-supplied address | Not applicable today: the API makes no outbound requests from user input |
| API8 Security misconfiguration | Open docs, missing headers, wide CORS | Headers (1.1), CORS allow-list (1.2), docs off (1.5) |
| API9 Improper inventory management | Old or forgotten endpoints | One versioned `/openapi.json`, reviewed on every release |
| API10 Unsafe consumption of APIs | Fake webhook calls | Signature check (2.6) |

## Reporting a vulnerability

Please report security problems privately, through this repository's Security tab (Report a vulnerability), rather than opening a public issue. I will acknowledge within a week. The live demo holds only simulated data.

## What this page does not cover

- A penetration test or a formal security review.
- Legal or compliance advice. Get that from a qualified person before real shops sign up.
- Payments, because there are none in scope.
- A native mobile app. Today Kal Kitna is a web app (a PWA).
