# 🔌 JSONPlaceholder API Testing – Postman & JMeter

**10Pearls Shine Internship – QA (Manual + Automation)**
**Assignment No. 4:** API Testing
**Author:** Husnaak Mansoor

## Overview

This repository contains functional API tests and a basic load test for the public **[JSONPlaceholder](https://jsonplaceholder.typicode.com)** REST API.

- **Postman:** functional testing of GET, POST, PUT and DELETE endpoints with automated test scripts
- **Apache JMeter:** basic performance (load) testing with multiple virtual users

## Repository Contents

| File | Description |
|------|-------------|
| [`JSONPlaceholder-API-Tests.postman_collection.json`](./JSONPlaceholder-API-Tests.postman_collection.json) | Postman collection: 7 requests with 32 automated tests |
| [`JSONPlaceholder.postman_environment.json`](./JSONPlaceholder.postman_environment.json) | Postman environment with the `baseUrl` variable |
| [`JSONPlaceholder-Load-Test.jmx`](./JSONPlaceholder-Load-Test.jmx) | JMeter test plan |
| [`screenshots/`](./screenshots) | Screenshots of Postman and JMeter results |

## Part 1 – Postman API Tests

### Requests

| Folder | Request | Method | Endpoint | Expected Status | Tests |
|--------|---------|--------|----------|:---------------:|:-----:|
| GET Requests | Get All Posts | GET | `/posts` | 200 | 6 |
| GET Requests | Get Single Post | GET | `/posts/1` | 200 | 5 |
| GET Requests | Get Posts by User | GET | `/posts?userId=1` | 200 | 4 |
| GET Requests | Get Non-Existing Post *(negative)* | GET | `/posts/9999` | 404 | 3 |
| POST Requests | Create New Post | POST | `/posts` | 201 | 5 |
| PUT Requests | Update Post | PUT | `/posts/1` | 200 | 5 |
| DELETE Requests | Delete Post | DELETE | `/posts/1` | 200 | 4 |
| | | | | **Total** | **32** |

### What the Tests Validate

- **Status codes:** 200, 201 and 404 as expected for each request
- **Response time:** every response is under 2000 ms
- **Response structure:** responses contain `id`, `title`, `body` and `userId`, and the `Content-Type` is JSON
- **Field values and types:** e.g. `id` is 1 for `/posts/1`, all posts filtered by `userId=1` belong to user 1, and POST/PUT return the same data that was sent

### Result

✅ **32 / 32 tests passed** in the Collection Runner.

### How to Run the Postman Tests

1. Install [Postman](https://www.postman.com/downloads/).
2. Click **Import** and import both JSON files: the collection and the environment.
3. Select the **JSONPlaceholder** environment (top right).
4. Hover over the **JSONPlaceholder API Tests** collection → **⋯ → Run collection** → **Run**.
5. View the results of all 32 tests in the Runner.

*Optional (command line):* with [Newman](https://www.npmjs.com/package/newman) installed:
```bash
newman run JSONPlaceholder-API-Tests.postman_collection.json -e JSONPlaceholder.postman_environment.json
```

## Part 2 – JMeter Load Test

### Test Plan Configuration

| Setting | Value |
|---------|-------|
| Thread Group (users) | 10 |
| Ramp-up period | 5 seconds |
| Loop count | 5 |
| Total requests | 50 |
| Endpoint | `GET https://jsonplaceholder.typicode.com/posts` |
| Assertion | Response code equals 200 |
| Listeners | View Results Tree, Summary Report |

### Results

| Samples | Average | Min | Max | Std. Dev. | Error % | Throughput |
|:-------:|:-------:|:---:|:---:|:---------:|:-------:|:----------:|
| 50 | 255 ms | 134 ms | 1247 ms | 182.56 ms | **0.00%** | **9.0 req/sec** |

### Analysis

- **Response time:** the average response time of **255 ms** is good for an API returning 100 records (~28.5 KB per response). Most requests completed well under 500 ms.
- **Spikes:** the maximum of **1247 ms** and a standard deviation of 182.56 ms show a few slower responses, most likely due to network latency between Pakistan and the API's servers rather than server load.
- **Throughput:** the API handled **9.0 requests per second** with 10 concurrent users.
- **Error rate:** **0%**; all 50 requests returned status 200.
- **Conclusion:** the API performed reliably under this light load with no failures.

### How to Run the JMeter Test

1. Install Java (8 or higher) and [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi).
2. Open JMeter (`bin/jmeter.bat` on Windows) → **File → Open** → `JSONPlaceholder-Load-Test.jmx`.
3. Click the green **▶ Start** button.
4. Open **Summary Report** and **View Results Tree** to see the results.

*Optional (command line, with an HTML report):*
```bash
jmeter -n -t JSONPlaceholder-Load-Test.jmx -l results.jtl -e -o report
```

## Screenshots

| # | Screenshot |
|---|------------|
| 01 | [Postman environment](./screenshots/01-postman-environment.png) |
| 02 | [Postman collection structure](./screenshots/02-postman-collection-structure.png) |
| 03 | [Get All Posts](./screenshots/03-get-all-posts.png) |
| 04 | [Get Single Post](./screenshots/04-get-single-post.png) |
| 05 | [Get Posts by User](./screenshots/05-get-posts-by-user.png) |
| 06 | [Get Non-Existing Post (404)](./screenshots/06-get-non-existing-post.png) |
| 07 | [POST – Create Post](./screenshots/07-post-create-post.png) |
| 08 | [PUT – Update Post](./screenshots/08-put-update-post.png) |
| 09 | [DELETE – Delete Post](./screenshots/09-delete-post.png) |
| 10 | [Collection Runner summary](./screenshots/10-collection-runner-summary.png) |
| 12 | [JMeter Thread Group](./screenshots/12-jmeter-thread-group.png) |
| 13 | [JMeter HTTP Request](./screenshots/13-jmeter-http-request.png) |
| 14 | [JMeter Summary Report](./screenshots/14-jmeter-summary-report.png) |
| 15 | [JMeter View Results Tree](./screenshots/15-jmeter-view-results-tree.png) |

## Notes

- **JSONPlaceholder is a fake API:** POST, PUT and DELETE return realistic responses, but no data is actually created, changed or deleted on the server.
- **Response time limit:** the limit was set to **2000 ms** instead of 1000 ms because network latency from Pakistan to the API's servers sometimes pushes single responses past 1 second; the limit still catches genuine slowness.

## Tools Used

- **Postman**: API requests, automated test scripts, Collection Runner
- **Apache JMeter 5.6.3**: load testing
- **JavaScript** (Postman test scripts, `pm.test` / `pm.expect`)
