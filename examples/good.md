# Incident Update: Checkout API Degradation

Status: Monitoring. Severity: SEV-2. Incident commander: @akira-sre. Comms lead: @lina-support.

Impact: Approximately 8% of checkout API requests in the us-east region saw elevated latency or 5xx errors. Billing, login, and dashboard components were not affected.

Started / detected: 2026-06-29 09:15 UTC. Latest update posted: 2026-06-29 09:45 UTC.

Mitigation / workaround: We failed traffic over to the secondary queue and rolled back the checkout worker deployment. Customers can retry checkout requests safely.

Next update: We will update again by 2026-06-29 10:15 UTC or sooner if the incident is resolved.

Timeline:

- 09:15 UTC investigating elevated checkout latency.
- 09:27 UTC identified queue saturation in checkout-worker.
- 09:36 UTC mitigated by failover and rollback.
- 09:45 UTC monitoring error rate recovery.

Support: Customers can subscribe at https://status.example.com/incidents/checkout-2026-06-29 or contact support@example.com.

RCA / postmortem: A public RCA follow-up will be posted within 3 business days after resolution.
