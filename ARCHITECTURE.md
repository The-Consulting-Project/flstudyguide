# FL Study Guide: architecture and decisions

This is a high-level product view, based on the founder case study and application structure reviewed on November 28, 2026. It is not a complete deployment or security audit.

```mermaid
flowchart LR
    Family[Parent or student browser] --> Web[Web frontend on Cloudflare Pages]
    Web --> Identity[Clerk identity]
    Web --> API[Application API on Render]
    API --> Identity
    API --> Data[(Study content and account data)]
```

## Decisions and tradeoffs

| Decision | Why it matters | Tradeoff |
|---|---|---|
| Separate frontend and API hosting | Public discovery and application services can evolve independently | Cross-service deployment and availability require coordination |
| Use a dedicated identity provider | Keep authentication separate from study-content features | Provider configuration and application permissions both need verification |
| Organize around courses and practice | Help families find materials that match a student's current class | Coverage must be communicated clearly as the catalog grows |

Hosting is described in the [founder case study](CASE-STUDY.md); the identity integration was confirmed in application dependencies. The data box is intentionally conceptual. This diagram does not assert particular data-storage vendors, permission coverage, performance results, or compliance certifications.

[Public walkthrough](WALKTHROUGH.md) · [Progress](PROGRESS.md)
