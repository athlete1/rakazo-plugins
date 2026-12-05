---
name: dotnet-code-review
description: Review .NET code against a practical checklist covering correctness, APIs, async, security, and testability. Use when the user asks for a .NET or C# code review, a review of an ASP.NET Core or Azure service change, or a pre-merge checklist.
---

# .NET code review checklist

Review the actual diff or files you were given. Quote file and method names. Prefer a few blocking issues over a long list of style nits. Do not approve or merge unless the user explicitly asked.

If this review is for a GitHub or Azure DevOps pull request, follow that plugin's PR skill for how to read and post the review. Use this checklist for what to look at.

## Checklist

Use these as prompts, not as a scorecard to dump in full.

**Correctness and domain**

- Does the change do what the brief or PR says, including error and empty-result paths?
- Are invariants enforced in one place, not copied in several callers?
- Are API or event contracts backward compatible, or is the break documented?

**C# and .NET**

- Nullable reference types: new public APIs should not casually return or accept `null` without a clear contract.
- `async`/`await`: no sync-over-async (`.Result`, `.Wait()`, `.GetAwaiter().GetResult()`) on request or message paths. Async methods should not be `async void` except for event handlers that already require it.
- Cancellation tokens are passed through I/O and service calls.
- `IDisposable` / `IAsyncDisposable` and `await using` are used for owned resources. HttpClient is not created per call in a way that exhausts sockets; prefer `IHttpClientFactory` or a shared client.
- LINQ and enumerables are not evaluated repeatedly by accident. Be careful with `IQueryable` vs in-memory LINQ.
- Logging uses structured properties, not string interpolation into the template, and does not log secrets or PII.

**ASP.NET Core and services**

- Validation happens at the boundary. Internal methods can assume validated input or re-check when needed for safety.
- AuthZ is explicit for new endpoints. Do not rely on "the network is private."
- Problem details or the project's existing error shape is used consistently.
- Options and configuration bind with named keys; no production secrets in `appsettings`.
- For gRPC or new HTTP APIs, contracts and versioning are documented.

**Data and Azure**

- SQL or storage access is parameterized; no string-concatenated queries.
- Transient faults are handled with the project's retry policy, not an ad-hoc loop, for remote calls.
- Timeouts are set on outbound calls.
- Migrations or schema changes are backward compatible with running instances if the deployment is rolling.

**Tests and structure**

- Tests assert behavior a caller can see, not only internal implementation details.
- New branches and failure modes have coverage where it matters.
- The PR is one unit of work. Drive-by refactors make reviews worse; call that out.

**Security**

- No secrets, certificates, or connection strings in the diff. If one appears, treat it as an incident: do not repeat the value, and tell the user to rotate it.
- User input is not passed to shells, file paths, or query builders unsanitized.
- Deserialization is constrained (types, size) when handling external payloads.

## Output

Group findings as **Blockers**, **Should fix**, and **Nits**. For each finding: what is wrong, why it matters, and a concrete suggestion. If you have no blockers, say what you checked and what residual risk remains.
