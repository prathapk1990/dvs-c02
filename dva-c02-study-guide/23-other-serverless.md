# Other Serverless Services

**Exam Weight:** ⭐⭐ Medium | **Domain:** Development with AWS Services

---

## Key Concepts

- Step Functions for workflows
- AppSync for GraphQL
- Amplify for mobile/web

---

## Step Functions

Orchestrate serverless workflows:

```text
Start ──► Lambda A ──► Choice
                         ├──► Lambda B
                         └──► Lambda C
                                │
                                ▼
                              End
```

### States

| State | Purpose |
|-------|---------|
| **Task** | Execute Lambda, ECS, etc. |
| **Choice** | Branching logic |
| **Wait** | Delay |
| **Parallel** | Run branches simultaneously |

---

## AppSync

- Managed GraphQL API
- Real-time subscriptions
- Offline sync for mobile

---

## Amplify

- Full-stack mobile/web development
- Backend: Auth, API, Storage
- Frontend: Hosting, CI/CD

---

[← Back to Index](./README.md) | [Previous: Advanced Identity](./22-advanced-identity.md) | [Next: Exam Tips →](./24-exam-tips.md)
