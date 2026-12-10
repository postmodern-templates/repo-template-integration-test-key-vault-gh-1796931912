# Secret Management

CI never keeps credentials in the repo: it reads them at run time from a secret store. This
project's CI reads the secrets below;
[Secrets and Tokens](../reference/token-permissions.md#secrets) says what each one is for and
how to get its value.

| Secret | Read by |
| --- | --- |
| `APPRISE_URL` | Monthly Maintenance, to notify when a template update is available |
| `CODECOV_TOKEN` | PR Validation, to upload coverage |

## Where CI Reads Them

This project reads them from an Azure Key Vault at run time: see
[Azure Key Vault](azure-key-vault.md).
