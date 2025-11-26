# Secure Identity & Access Management with Cognito & API Gateway

Complete Terraform infrastructure for secure authentication and authorization using Amazon Cognito and API Gateway with MFA.

## Architecture

```
User → Cognito (Auth + MFA) → API Gateway (Authorizer) → Protected Resources
```

## Quick Deploy

```bash
cd backend
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform apply
```

## Security Features

- **MFA Required**: TOTP-based multi-factor authentication
- **Strong Password Policy**: 8+ chars, mixed case, numbers, symbols
- **JWT Token Validation**: API Gateway Cognito authorizer
- **Email-based Login**: Username attributes configured for email
- **CORS Enabled**: Web application support
- **CloudWatch Logging**: Full audit trail

## Testing Guide

### 1. Create User
```bash
# Get pool ID
terraform output cognito_user_pool_id

# Create user
aws cognito-idp admin-create-user \
  --user-pool-id us-east-1_XXXXXXXXX \
  --username your-email@example.com \
  --temporary-password TempPass123! \
  --message-action SUPPRESS

# Set permanent password
aws cognito-idp admin-set-user-password \
  --user-pool-id us-east-1_XXXXXXXXX \
  --username <UUID_FROM_RESPONSE> \
  --password SecurePass123! \
  --permanent
```

### 2. Setup MFA
```bash
# Login (triggers MFA setup)
aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $(terraform output -raw cognito_user_pool_client_id) \
  --auth-parameters USERNAME=your-email@example.com,PASSWORD=SecurePass123!

# Get MFA secret
aws cognito-idp associate-software-token \
  --session "<SESSION_FROM_ABOVE>"

# Add secret to Google Authenticator/Authy
# Verify with 6-digit code
aws cognito-idp verify-software-token \
  --session "<NEW_SESSION>" \
  --user-code 123456

# Complete MFA setup
aws cognito-idp respond-to-auth-challenge \
  --client-id $(terraform output -raw cognito_user_pool_client_id) \
  --challenge-name MFA_SETUP \
  --session "<SESSION>" \
  --challenge-responses SOFTWARE_TOKEN_MFA_CODE=123456
```

### 3. Test Protected API
```bash
# Login with MFA
aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $(terraform output -raw cognito_user_pool_client_id) \
  --auth-parameters USERNAME=your-email@example.com,PASSWORD=SecurePass123!

# Respond to MFA challenge
aws cognito-idp respond-to-auth-challenge \
  --client-id $(terraform output -raw cognito_user_pool_client_id) \
  --challenge-name SOFTWARE_TOKEN_MFA \
  --session "<SESSION>" \
  --challenge-responses SOFTWARE_TOKEN_MFA_CODE=123456

# Call protected endpoint
curl -H "Authorization: Bearer <ACCESS_TOKEN>" \
     $(terraform output -raw protected_endpoint_url)
```

## Outputs

After deployment, get important values:
```bash
terraform output cognito_user_pool_id
terraform output cognito_user_pool_client_id
terraform output cognito_hosted_ui_url
terraform output protected_endpoint_url
```

## Hosted UI

Alternatively, use Cognito's built-in web interface:
```bash
terraform output cognito_hosted_ui_url
```

## Cost Estimate

- **Cognito**: ~$0.0055 per monthly active user
- **API Gateway**: ~$3.50 per million requests
- **CloudWatch**: Minimal logging costs
- **Total**: $0.20-0.80/month for development

## Cleanup

```bash
terraform destroy
```

## File Structure

```
backend/
├── main.tf                    # Provider configuration
├── variables.tf               # Input variables
├── cognito.tf                # Cognito User Pool & Identity Pool
├── iam.tf                    # IAM roles and policies
├── api_gateway.tf            # API Gateway with authorizer
├── outputs.tf                # Output values
├── terraform.tfvars.example  # Configuration template
└── README.md                 # This file
```