# Booker API Tests

[![API tests](https://github.com/A160LKN/booker-api-tests/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/A160LKN/booker-api-tests/actions/workflows/tests.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

Automated tests for the REST API of the [Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html) hotel booking training service.

**Allure report of the latest run:** https://a160lkn.github.io/booker-api-tests/

## About

- **Purpose:** Automated tests for a public booking REST API.
- **Problem it solves:** Show the full API testing cycle against an external service: functional checks, contracts, auth and reporting.
- **Who it is for:** QA engineers learning API testing.
- **Status:** Complete; runs in CI and publishes an Allure report.

## Stack

- Python 3.10+
- requests
- pytest
- Pydantic — data models and contract checks
- Allure Report
- Postman and Newman

## What is tested — 18 API tests and 23 model checks

**Availability and auth**
- the service answers `/ping`;
- valid credentials get a token, invalid ones do not.

**Bookings (CRUD)**
- create, get by id, search by first and last name;
- full (`PUT`) and partial (`PATCH`) update, checking that changes persisted;
- deletion and a check that the booking is gone;
- `404` for a non-existent booking.

**Security**
- without a token or with a forged one a booking cannot be changed or deleted — and the data stays intact.

**Validation**
- creation without required fields (parameterised test).

**Data models** — offline, in a fraction of a second (`pytest -m unit`)
- the model rejects invalid responses: a number as a string, a fractional or negative price, an empty name, an extra field, a non-existent date, checkout before checkin, a token together with an auth error.

## API contract with Pydantic

Every response is checked by a model rather than a set of separate `assert`s:

```python
created = CreatedBooking.model_validate(response.json())
assert created.booking == booking
```

A single `Booking` model serves both as the request body and as the response check. The models are strict:
- `"150"` instead of `150` is an error, not a silent type coercion;
- **an extra field in a response is an error**: if the API starts returning something new, a test will say so;
- dates are validated as real dates, not by a mask: `2027-02-30` fails; checkout cannot precede checkin.

The models themselves are covered by tests — a model that lets an invalid response through is worse than none.

## Postman collection

[`postman/booker.postman_collection.json`](postman/booker.postman_collection.json) — the same scenarios for manual checks and demos: 13 requests, 35 checks.

- requests are linked by variables: the auth token and the created booking id flow into later requests;
- every request has `pm.test` checks; creation also validates the response against a JSON schema;
- in CI the collection runs through **Newman** as a separate job.

Import: Postman → Import → pick the file → Run collection.

## API quirks and bugs found

| What | Expected | Actual |
| --- | --- | --- |
| Wrong password in `POST /auth` | `401 Unauthorized` | `200 OK` with `{"reason": "Bad credentials"}` |
| Successful `DELETE /booking/{id}` | `200 OK` or `204 No Content` | `201 Created` |
| `POST /booking` without a required field | `400 Bad Request` | `500 Internal Server Error` |

Tests for the last bug are marked `xfail`: the run stays green while the report shows the defect is known. Once the bug is fixed, the test reports `XPASS`.

## Highlights

- **API client** `BookerClient` — one method per endpoint; tests know nothing about URLs and headers;
- **contract checks** with Pydantic models;
- **fixtures with cleanup**: every booking a test creates is deleted afterwards;
- **unique test data**: the API is shared by everyone, so each booking gets a unique name;
- the token is requested **once** per run (`scope="session"`);
- every request and response is **attached to the Allure report**;
- **CI on GitHub Actions**: pytest and the Postman collection on every change and weekly on a schedule. The test stand is third-party and free, so in CI a test that fails because of the network or a 5xx from the stand is retried up to twice; logic failures are not retried.

## Structure

```
├── api
│   └── client.py         — API client
├── models
│   └── booking.py        — Pydantic data models
├── data
│   └── payloads.py       — test data
├── postman
│   └── booker.postman_collection.json
├── tests
│   ├── unit
│   │   └── test_models.py — offline model checks
│   ├── test_health_auth.py
│   └── test_booking.py
├── conftest.py           — fixtures: client, token, booking with cleanup
├── pytest.ini
└── requirements.txt
```

## Running

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

pytest            # all tests
pytest -m unit    # models only — offline

# Postman collection from the command line
npx newman run postman/booker.postman_collection.json

# Allure report
allure serve allure-results
```

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
