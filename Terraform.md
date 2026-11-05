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

Not used