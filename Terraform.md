Things must be set up correctly in AWS in order to use this way of authorization.

Terraform is authorized to perform operations on my AWS account with the use of SSO.

I have profile and credentials configured in default locations:

`~/.aws/config`

```ini
[profile terraform-admin-sandbox]
sso_session = terraform-sandbox-sso
sso_account_id = <my-account-id>
sso_role_name = AdministratorAccess
region = us-east-1
output = json

[sso-session terraform-sandbox-sso]
sso_start_url = https://<my-access-portal-subdomain>.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access
```

`~/.aws/credentials`

```ini
Not used in this case
```

To authorize Terraform I am calling AWS SSO login and follow instructions:

```shell
aws sso login --profile terraform-admin-sandbox
```

To confirm the identity is correct use:

```shell
aws sts get-caller-identity --profile terraform-admin-sandbox
```