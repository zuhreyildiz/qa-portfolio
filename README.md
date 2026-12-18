# QA Portfolio - Zühre Yıldız

Manual and API testing projects. I am building my QA skills with hands-on work on public demo applications.

Manuel ve API test projelerim. Herkese açık demo uygulamalar üzerinde uygulamalı çalışıyorum.

## Projects / Projeler

### 1. SauceDemo - Manual Testing (saucedemo.com)

- Wrote **16 test cases** for `standard_user` (login, cart, checkout) in **Qase**.
- Ran them in one test run: **15 passed, 1 failed**.
- Reported **2 bugs in Jira**:
  - Checkout works with an empty cart and a $0 order is completed (`standard_user`).
  - Remove button does not work on the product list page (`problem_user`).
- Connected Qase and Jira, so each failed test links to its bug.

| Area | Result |
| --- | --- |
| Test cases written | 16 (`standard_user`) + 1 (`problem_user`) |
| Test run | 15 passed, 1 failed |
| Bugs reported | 2 |

### 2. Restful-booker - API Testing with Postman

Collection: [`restful-booker.postman_collection.json`](./postman/restful-booker.postman_collection.json)

| Request | What it checks |
| --- | --- |
| GET /booking | Status 200, list is not empty, `bookingid` exists |
| GET /booking/{id} | Status 200, `firstname` and `lastname` exist |
| POST /booking | Booking is created, sent name comes back |
| GET /booking/99999999 | Negative test: status 404 |

Result: **9 tests, 9 passed, 0 failed.**

Note: `POST /booking` returned `200`. I expected `201 Created`. I wrote the test as "200 or 201" and noted the difference.

Screenshot: [`screenshots/postman-run-results.png`](./screenshots/postman-run-results.png)

## Tools / Araçlar

Qase, Jira, Postman, saucedemo.com, restful-booker.herokuapp.com

## How to run the Postman collection

1. Open Postman and click **Import**.
2. Select `postman/restful-booker.postman_collection.json`.
3. Open the collection menu, choose **Run collection**, then click **Run**.

## Next steps / Sıradaki adımlar

- DELETE and authentication (token) tests
- Basic UI automation with Playwright
- SQL basics
