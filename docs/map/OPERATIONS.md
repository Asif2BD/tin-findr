# Operations map

| Task                               | Where                                                                                  | Notes                                          |
| ---------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Local setup and fast checks        | [operations guide](../guides/OPERATIONS.md#local-setup-and-checks)                     | Commands and privacy checks.                   |
| CI and branch/PR conventions       | [operations guide](../guides/OPERATIONS.md#ci-preview-production-release-and-rollback) | Assigned branches; no automation push to main. |
| Preview and production publishing  | [operations guide](../guides/OPERATIONS.md#ci-preview-production-release-and-rollback) | Git sync is not Publish.                       |
| What ships and generated output    | [operations guide](../guides/OPERATIONS.md#ci-preview-production-release-and-rollback) | Routers stay outside public assets.            |
| Rollback and health check          | [operations guide](../guides/OPERATIONS.md#ci-preview-production-release-and-rollback) | Check live pages after release.                |
| Build configuration                | [operations guide](../guides/OPERATIONS.md#deployment-model--important)                | Lovable preset owns plugins.                   |
| Secret names and external services | [operations guide](../guides/OPERATIONS.md#configuration-secrets-external-services)    | Never document credential values.              |
| Analytics credentials and behavior | [analytics guide](../guides/ANALYTICS.md)                                              | Optional counter.                              |
