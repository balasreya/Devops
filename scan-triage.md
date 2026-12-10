# Synthetic scan finding triage
| Finding | Decision | Owner | Evidence to check |
| Finding | Decision and reason | Owner | Follow-up evidence |
|---|---|---|---|
| SYNTHETIC-1 — HTTP parser, critical | Patch promptly because it is reachable through public requests and a patched version is available. | App/dependency maintainer | Identify the affected package, update it, and verify the fixed version is in the runtime image. |
| SYNTHETIC-2 — compiler, high | Investigate whether the build-only compiler is present in the final runtime image. Do not mark it resolved until checked. | Build/release maintainer | Check the final image or its software inventory; remove or update the compiler if it is included. |
| SYNTHETIC-3 — optional library, medium | Investigate whether the app can reach the library. There is no patch yet, so monitor for one and document any mitigation. | App/library maintainer | Record the reachability check and next review date. |