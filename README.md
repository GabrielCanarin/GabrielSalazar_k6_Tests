# Performance Tests · Grafana k6

**English** | [Português](README.pt-BR.md)

Load test for a public REST API written with Grafana k6. The script ramps virtual users in stages, checks every response and fails the run if the latency or error thresholds are broken.

## What the test does

- Calls the shuffle endpoint of the [Deck of Cards API](https://deckofcardsapi.com/)
- Ramps from 10 to 300 virtual users in four stages, about 5 minutes in total
- Checks the status code and the response time of every request

## Thresholds

| Metric | Limit |
| --- | --- |
| Successful requests | more than 95% |
| Response time, 95th percentile | under 5.7 s |
| Average response time | under 10 s |
| Failed requests | under 12% |

## Highlights

- **Staged load profile** to watch how the API behaves as traffic grows
- **Custom metrics** with a `Trend` for duration and a `Rate` for success
- **HTML report** generated at the end of the run in `src/output/index.html`
- **CI:** a GitHub Actions workflow with the official Grafana k6 actions, started by hand

## Stack

JavaScript · Grafana k6 · GitHub Actions · Prettier

## Getting started

Install [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/), then run:

```bash
k6 run src/tests/Tests.spec.js
```

The summary shows in the terminal and the HTML report is saved in `src/output/index.html`.

## A note on load

The test sends real traffic to a public API. Run it only now and then, which is why the CI workflow starts only on demand.

## Credits

Built on top of a k6 template by Leandro Ugioni, released under the MIT License.
