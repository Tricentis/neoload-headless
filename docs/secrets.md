# Secrets in a NeoLoad project

A load-test secret is a sensitive value used during a test:

- A username or password used to authenticate against the system under test
- Credentials a SQL variable uses to connect to a database

Test credentials that do not give access to sensitive data can stay in clear text in the project and be committed to Git.

Values that must be masked use a Secret vault:

1. Connect your vault in the NeoLoad Web UI. See [documentation](https://docs.tricentis.com/neoload-web-v2/en-us/content/admin_guide/manage_secrets_vaults.htm)
2. Declare a `secret_vault` variable in the project (see the [as-code documentation](https://github.com/Neotys-Labs/neoload-models/blob/v3/neoload-project/doc/v3/variables.md#secret-vault-variable)).
3. `checkvu` then retrieves the secret values from NeoLoad Web at runtime.
4. When you run the test from NeoLoad Web, the secrets are retrieved the same way.
