# Networking and Observability Quiz

## Networking

### 1. Walk through a DNS lookup.

A client checks local caches and resolver configuration, then queries a recursive resolver. The resolver may consult authoritative DNS and return records with a TTL. Test both resolution and subsequent routing, TLS, and application behavior.

### 2. What is the difference between TCP and UDP?

TCP provides an ordered, reliable byte stream with connection management and congestion control. UDP sends independent datagrams without delivery guarantees.

### 3. What happens during a TLS handshake?

Peers negotiate protocol and cryptographic parameters, authenticate server and optionally client certificates, establish shared session keys, and then protect application data.

### 4. How do you debug a service reachable from one network but not another?

Compare DNS answers, routes, firewall rules, ACLs, NAT, listener bindings, and return paths. Check flow logs or packet captures where permitted and account for source-IP allowlists.

### 5. What is MTU, and how can an MTU mismatch appear?

MTU is the largest packet payload a link can carry without fragmentation. Tunnels reduce effective MTU; mismatches can cause selective hangs or failures for large packets.

### 6. What is the difference between latency, throughput, and packet loss?

Latency is delivery time, throughput is successful data transferred per unit time, and packet loss is the fraction of packets that fail to arrive. Measure all at the relevant path and time scale.

## Observability and Incident Response

### 7. What are metrics, logs, and traces best suited for?

Metrics show aggregated numeric behavior over time; logs record discrete events with context; traces show work across services and spans. Correlate them with consistent identifiers and timestamps.

### 8. What is the difference between a symptom alert and a cause alert?

A symptom alert signals user-visible impact, such as elevated error rate or latency. A cause alert points to a suspected contributing condition, such as saturation or dependency failure.

### 9. How do you define an SLI and SLO?

An SLI is a measured indicator of service behavior, such as successful request ratio or latency. An SLO is a target for that indicator over a defined window.

### 10. What is an error budget?

It is the allowable unreliability implied by an SLO over its measurement window. Teams can use budget consumption to inform release risk and reliability investment.

### 11. How do you respond to a production incident?

Establish impact and ownership, communicate clearly, stabilize service, and use evidence to test hypotheses. Preserve a timeline, verify recovery with user-facing indicators, and follow with blameless corrective actions.

### 12. Why is high-cardinality labeling a problem?

Every unique label combination can create a separate time series, increasing storage, memory, and query cost. Avoid unbounded labels such as request IDs in metrics.

### 13. How do you tune an alert to reduce noise?

Alert on actionable conditions tied to user impact, use suitable aggregation and duration, account for missing data and seasonality, and provide responders with runbooks.

### 14. How do you handle secrets and personal data in observability systems?

Avoid collecting them, redact at ingestion, restrict access and retention, encrypt data, and audit access. Test redaction because logs and traces often propagate widely.
