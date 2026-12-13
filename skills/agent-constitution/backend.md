# Backend

What must remain true if another client calls this service tomorrow? <!-- R2 -->

- **Access.** Enforce authorization on the server for the actor, resource and action. Deny by default. Validate untrusted inputs at each trust boundary. Parameterize queries, protect secrets and limit what errors and logs reveal. <!-- P16, P17 -->
- **Writes.** Protect invariants close to the data. Consider duplicate, concurrent and late writes. Guard retries against duplicate effects. Keep derived state consistent when the source changes. Plan migrations, recovery and compatibility for existing clients and data. <!-- P13, P15 -->
- **Failures.** Bound waits on dependencies. Decide what callers can do after a timeout or partial failure. Provide enough safe diagnostic context to distinguish a failed request from a successful one. <!-- R2, P17 -->
- **Cost.** Prefer the simplest design that meets real constraints. Justify dependencies by the work they save and the burden they add. Bound expensive work and measure performance claims under representative load. <!-- R1, R2 -->

Check the behavior at the boundary where the risk lives, including an unauthorized or conflicting request when relevant. <!-- P13 -->
