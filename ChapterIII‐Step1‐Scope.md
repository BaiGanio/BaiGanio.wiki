- [[« Home|Home]] 
- [[« System-Design-Interview-(Part-I)|System-Design-Interview-(Part-I)]]

## These are the kinds of questions strong candidates ask to shape the system before designing anything.

## 🔍 More examples of what to clarify in Step

📦 Data characteristics
What data do we store

Average object size (tweet size, image size, message size)

Retention period

Read/write ratio

⏱️ Performance expectations
Latency requirements (real‑time, near‑real‑time, async)

Throughput expectations

SLA/SLO targets

🌍 Geographic considerations
Single region or multi‑region

Data residency requirements

Cross‑region latency constraints

🔐 Security & privacy
Authentication method

Authorization model (RBAC, ACLs)

Sensitive data handling

Compliance constraints (GDPR, HIPAA, etc.)

⚙️ Functional boundaries
What features are in scope

What features are explicitly out of scope

What the MVP must include

📈 Growth expectations
Expected scale in 1 year, 3 years

Peak vs average traffic

Burst patterns (e.g., Black Friday, New Year’s Eve)

🔄 Consistency & correctness
Strong vs eventual consistency

Tolerance for stale reads

Idempotency requirements

💥 Failure assumptions
What happens when a service goes down

Acceptable degradation

Recovery expectations

🧩 Integration points
External APIs

Third‑party services

Legacy systems