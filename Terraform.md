Things must be set up correctly in AWS in order to use this way of authorization.

# Prerequisites

- Terraform CLI (I have updated mine to 1.17.1, I use `tfenv`)
- AWS CLI (mine was 2.17.32)
- AWS account with associated credentials

# Backend

I have created S3 bucket for Terraform to store the infrastructure state in. Here are some key facts about the S3 bucket:

- **Bucket type**: General purpose
- **Bucket namespace**: Account Regional namespace
- **Object Ownership**: ACLs disabled
- **Block all public access**
- **Bucket Versioning**: Enable

I also enforce resource tagging, for example I always tag resources to know which project they belong to. In thos case it is `project:aws-serverless-task-scheduler`.

# Authorizing Terraform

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
To let Terraform know which profile to use I set `AWS_PROFILE` environment variable.

```shell
export AWS_PROFILE=terraform-admin-sandbox
```

To authorize Terraform I am calling AWS SSO login and follow instructions:

```shell
aws sso login --profile terraform-admin-sandbox
```

To confirm the identity is correct use:

```shell
aws sts get-caller-identity --profile terraform-admin-sandbox
```

# Workflow

I tun Terraform either from environment root or from project root. When run from project root we need to let Terraform know the directory with configuration files.

```shell
terraform -chdir=infra/terraform/environments/sandbox init
```