# Incident: 2026-12-03 09-34-12 MST

## Summary

Between 09:34 and 10:00 MST on 12/03/26, 51 of 103 pizza orders failed with
HTTP 500 — 49.5% of all order attempts in the window. The event was triggered
by vendor chaos enabled in the JWT Pizza Factory, which made the factory return
500 `"chaos monkey"` for roughly half of all pizza creation requests.

The JWT Pizza Service itself stayed healthy throughout. It accepted every
order, wrote the order to the database before calling the factory, and correctly
propagated the factory failure to the caller. The event was detected by the
`JWT Pizza - factory returned 5xx` alert at 09:38 MST, which paged the on-call
engineer through Grafana IRM.

The engineer opened the `followLinkToEndChaos` URL carried in the factory's
error response at 09:59 MST, which ended the chaos, and verified recovery with a
successful order at 10:00:38 MST. This was a SEV-2 incident affecting 49.5% of
order attempts during the 25 minute window.

No application code was changed and no deployment was performed. The failure
was entirely external to the service.

## Detection

The incident was detected when `JWT Pizza - factory returned 5xx` transitioned
to Alerting at 09:38 MST and paged the on-call engineer through the
`JWT Pizza OnCall` escalation chain in Grafana IRM.

The rule expression is:

```logql
sum(count_over_time({component="jwt-pizza-service", type="factory"} | json | status >= 500 [5m])) > 0
```

with `for: 2m`.

Four rules fired, in this order:

| Time (MST) | Rule | Signal |
|---|---|---|
| 09:38 | `factory returned 5xx` | Factory responses with `status >= 500` in Loki |
| 09:39 | `pizza creation failures` | `pizza_creation_failures_total` increase > 2 |
| 09:40 | `server errors in logs` | `type=http level=error` entries in Loki |
| 09:40 | `HTTP 5xx responses` | `sum(increase(http_requests_total{status=~"5.."}[10m]))` > 3 |

The first failure occurred at 09:34:12 MST and the first page landed at 09:38,
giving a time-to-detect of roughly **3 minutes 50 seconds**. The delay is the
combination of the 2-minute `for:` period and the rule evaluation interval.

Time to detect could be improved by evaluating this rule every 30 seconds and
reducing `for:` to 1 minute, which would page in under two minutes.

## Impact

For 25 minutes 24 seconds, between 09:34:12 and 09:59:36 MST on 12/03/26, pizza
orders failed intermittently.

Measured impact from the request logs:

```
order attempts   103
succeeded         52
failed            51   (49.5%)
```

Customers whose orders failed received HTTP 500 with the body below and no
pizza JWT, so the delivery page could not verify their order:

```json
{
  "message": "Failed to fulfill order at factory",
  "followLinkToEndChaos": "https://pizza-factory.cs329.click/api/support/df30173150784b12ad02b8242fe980f8/report/uznuvhu6"
}
```

Because the order row is written to the database before the factory call, the
failed orders still exist in the order table without a corresponding pizza JWT.
This is expected behaviour, not data corruption.

No support tickets were raised; the impact was visible in the dashboards and in
the on-call page.

## Timeline

All times MST (UTC−7), with UTC alongside.

| MST | UTC | Event |
|---|---|---|
| 09:34:12 | 16:34:12 | First factory 500 (`"chaos monkey"`) recorded |
| 09:38:00 | 16:38:00 | `factory returned 5xx` → Alerting, page sent |
| 09:39:00 | 16:39:00 | `pizza creation failures` → Alerting |
| 09:40:00 | 16:40:00 | `server errors in logs` and `HTTP 5xx responses` → Alerting |
| 09:59:36 | 16:59:36 | Last factory 500 recorded |
| 09:59:36 | 16:59:36 | `followLinkToEndChaos` opened — factory returned `{"message":"Problem resolved. Pizza is back on the menu!"}` |
| 10:00:00 | 17:00:00 | Incident acknowledged and declared in Grafana IRM |
| 10:00:38 | 17:00:38 | Recovery verified — `POST /api/order` → 200 with pizza JWT |
| 10:14:00 | 17:14:00 | All 12 alert rules return to Normal |

Total customer impact: **25 minutes 24 seconds**. Alerting remained active for
a further 14 minutes while the 10-minute `increase()` windows drained.

## Response

The on-call engineer received the first page at 09:38 MST. The engineer opened
the logs dashboard and read the `type=factory` entry for a failed order, which
contained the factory's response body:

```json
{
  "time": "2026-12-03T16:34:12.851Z",
  "phase": "response",
  "method": "POST",
  "url": "https://pizza-factory.cs329.click/api/order",
  "status": 500,
  "responseBody": {
    "message": "chaos monkey",
    "reportUrl": "https://pizza-factory.cs329.click/api/support/df30173150784b12ad02b8242fe980f8/report/uznuvhu6"
  },
  "durationMs": 14.088,
  "level": "info",
  "type": "factory"
}
```

A single-order diagnostic (`npm run diagnose`) confirmed the failure and printed
the same remediation URL:

```
GET /                -> 200 (314ms)
PUT /api/auth        -> 200 (281ms)
GET /api/order/menu  -> 200 (71ms, 5 items)
GET /api/franchise   -> 200 (72ms)

POST /api/order      -> 500 (110ms)
{
  "message": "Failed to fulfill order at factory",
  "followLinkToEndChaos": "https://pizza-factory.cs329.click/api/support/df30173150784b12ad02b8242fe980f8/report/uznuvhu6"
}
```

The engineer opened the link at 09:59:36 MST. The factory responded
`{"message":"Problem resolved. Pizza is back on the menu!"}` and the failures
stopped immediately.

The incident was acknowledged and declared in Grafana IRM at 10:00 MST, and
resolved once all four alert groups cleared. Recovery was verified by placing a
fresh order at 10:00:38 MST, which returned 200 with a valid pizza JWT.

Notably, the service never stopped serving. Browse, login, menu, and franchise
endpoints were unaffected for the entire window; only pizza creation failed.

## Root cause

Chaos was active on the `aearl6` vendor in the JWT Pizza Factory. While chaos is
enabled, the factory's `POST /api/order` returns HTTP 500 with
`{"message":"chaos monkey"}` and a `reportUrl` for approximately half of the
requests it receives. The failure period is chosen by the factory, not the
service.

The JWT Pizza Service handled the dependency failure correctly — it returned an
error rather than hanging or crashing — but it has no retry, no timeout budget,
and no circuit breaker for the factory, so every request the factory rejected
became a customer-facing 500.

This is the first incident of this class for this service. There is no previous
incident with the same root cause.

## Resolution

The chaos was ended by opening the `followLinkToEndChaos` URL returned in the
factory's error body at 09:59:36 MST.

Recovery was verified three ways:

1. `POST /api/order` returned 200 with a valid pizza JWT at 10:00:38 MST.
2. `sum(increase(pizza_creation_failures_total[10m]))` returned to 0.
3. All four firing rules returned to Normal by 10:14 MST.

Time to mitigate was 25 minutes 24 seconds from the first failure and 21 minutes
from the first page. No code change, redeploy, or infrastructure change was
required.

## Prevention

The failure was intentional and external, so it cannot be prevented at the
source. What can be improved is the service's tolerance of a failing factory and
the speed of detection:

- **Detection latency.** The `factory returned 5xx` rule took ~4 minutes to
  page. Evaluating it every 30 seconds with `for: 1m` would halve that.
- **Remedy location.** The remediation URL only existed in the log line. Adding
  `responseBody_reportUrl` to the alert annotation would put it in the page
  itself.
- **Tolerance.** A short factory timeout plus a single retry would absorb a
  transient failure; a circuit breaker would fail fast instead of holding the
  request open for the factory's full latency.
- **Log level.** `factoryLogger` records a 500 response at `level: "info"`
  because the request succeeded at the transport layer. A 5xx factory response
  is an error condition and should be logged at `warn` or `error`, so it appears
  in generic error dashboards without a `status >= 500` filter.

## Action items

1. Evaluate `JWT Pizza - factory returned 5xx` every 30s with `for: 1m`.
   Owner: on-call engineer.
2. Add `responseBody_reportUrl` to the `pizza creation failures` and
   `factory returned 5xx` alert annotations. Owner: on-call engineer.
3. Log factory 5xx responses at `warn` instead of `info` in
   `src/logger.js#factoryLogger`. Owner: service owner.
4. Add a factory request timeout and circuit breaker. Owner: service owner.

---

## Appendix — evidence

Failure count and order outcomes, from Loki:

```logql
sum(count_over_time({component="jwt-pizza-service"} | json | type="factory" | status >= 500 [5m]))
{component="jwt-pizza-service"} | json | type="http" | path="/api/order"
```

Order attempt distribution for 16:34–17:00 UTC: `{"200": 52, "500": 51}`.

First and last failing factory responses:

```
2026-12-03T16:34:12.851Z  status=500  "chaos monkey"  durationMs=14.088
2026-12-03T16:59:36.759Z  status=500  "chaos monkey"  durationMs=18.917
```

Alert state at 10:14 MST: 12 rules Normal, `http_requests_total{status=~"5.."}`
increase over 10m = 0.
