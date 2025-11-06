# n8n Workflows Collection

This repository contains n8n workflows for various integration and automation tasks.

## Available Workflows

1. **Coupa to ManagerPlus Purchase Order Sync** (`coupa-to-managerplus-po-sync.json`) - Automatically synchronizes purchase order data from Coupa to ManagerPlus/Eptura
2. **AWS Secrets Manager Retrieval** (`aws-secrets-manager-simple.json`) - REST API endpoint to retrieve secrets from AWS Secrets Manager

---

# Coupa to ManagerPlus Purchase Order Sync

This n8n workflow automatically synchronizes purchase order data from Coupa to ManagerPlus/Eptura, ensuring that ManagerPlus always reflects the latest PO information from Coupa (the source of truth).

## Overview

The workflow:
- Runs continuously every 5 minutes (configurable)
- Fetches updated purchase orders from Coupa
- Checks if each PO exists in ManagerPlus
- Creates new POs or updates existing ones to "true them up" with Coupa data
- Handles errors gracefully and logs all sync operations

## Workflow Architecture

### Nodes:

1. **Schedule Trigger**: Runs every 5 minutes (configurable)
2. **Get Coupa POs**: Fetches POs from Coupa API (updated in last 10 minutes)
3. **Normalize Coupa Data**: Extracts and standardizes PO fields
4. **Split In Batches**: Processes POs one at a time
5. **Check PO Exists in ManagerPlus**: Queries ManagerPlus for existing PO
6. **PO Exists?**: Decision node - route to create or update
7. **Create PO in ManagerPlus**: Creates new PO if not exists
8. **Update PO in ManagerPlus**: Updates existing PO to match Coupa data
9. **Merge**: Combines results from create/update operations
10. **Format Result**: Formats sync results for logging
11. **Loop Back**: Processes next PO in batch

## Prerequisites

### n8n Installation
- n8n version 1.0+ recommended
- Running n8n instance (self-hosted or cloud)

### API Credentials Required

#### Coupa API
You'll need to configure Coupa API credentials in n8n:
- API Key or OAuth credentials
- Base URL for your Coupa instance
- Appropriate permissions to read purchase orders

#### ManagerPlus/Eptura API
You'll need to configure ManagerPlus API credentials in n8n:
- API Key or OAuth credentials
- Base URL for your ManagerPlus instance
- Permissions to create and update purchase orders

## Setup Instructions

### 1. Import the Workflow

1. Open your n8n instance
2. Click on "Workflows" in the left sidebar
3. Click "Import from File"
4. Select `coupa-to-managerplus-po-sync.json`
5. The workflow will be imported with all nodes configured

### 2. Configure Environment Variables

Set the following environment variables in your n8n instance:

```bash
COUPA_BASE_URL=https://your-instance.coupahost.com
MANAGERPLUS_BASE_URL=https://your-instance.managerplus.com
```

Or add them in n8n's settings under Settings → Environment Variables.

### 3. Configure API Credentials

#### Coupa API Credential
1. Go to Credentials in n8n
2. Create a new credential of type "HTTP Request Auth" or custom Coupa credential
3. Name it "Coupa API" (ID: 1)
4. Add your Coupa API authentication details:
   - **Authentication Type**: API Key or OAuth2
   - **API Key Header Name**: `X-COUPA-API-KEY` (if using API key)
   - **API Key**: Your Coupa API key

#### ManagerPlus API Credential
1. Go to Credentials in n8n
2. Create a new credential of type "HTTP Request Auth" or custom ManagerPlus credential
3. Name it "ManagerPlus API" (ID: 2)
4. Add your ManagerPlus API authentication details:
   - **Authentication Type**: API Key, Bearer Token, or OAuth2
   - Configure based on your ManagerPlus API requirements

### 4. Customize the Workflow (Optional)

#### Adjust Polling Interval
In the "Schedule Trigger" node, modify the interval:
- Default: Every 5 minutes
- Change `minutesInterval` value to your preferred frequency

#### Modify Coupa Query Parameters
In the "Get Coupa POs" node, adjust:
- `status`: Filter by PO status (default: "approved")
- `updated_at[gt_or_eq]`: Time window for updates (default: last 10 minutes)
- `limit`: Number of POs per request (default: 100)

#### Customize Field Mapping
In the "Normalize Coupa Data" node, adjust field mappings based on your Coupa schema.

In the "Create/Update PO" nodes, modify the JSON body to match your ManagerPlus API schema.

### 5. Activate the Workflow

1. Click "Active" toggle in the top-right corner
2. The workflow will start running on the defined schedule

## Data Flow

```
Coupa (Source of Truth)
    ↓
[Fetch POs updated in last 10 min]
    ↓
[Normalize Data]
    ↓
For Each PO:
    ↓
[Check if exists in ManagerPlus]
    ↓
    ├─→ [NOT EXISTS] → [CREATE PO]
    │                       ↓
    └─→ [EXISTS] → [UPDATE PO (True Up)]
                            ↓
                    [Log Result]
```

## Field Mapping

The workflow maps the following fields from Coupa to ManagerPlus:

| Coupa Field | ManagerPlus Field | Description |
|-------------|-------------------|-------------|
| `id` | `source_id` | Coupa PO ID (for reference) |
| `po_number` / `number` | `po_number` | PO Number (primary identifier) |
| `supplier.name` | `supplier_name` | Supplier name |
| `total` / `total_amount` | `total_amount` | Total PO amount |
| `currency.code` | `currency` | Currency code |
| `status` | `status` | PO status |
| `created_at` | `created_date` | Creation timestamp |
| `updated_at` | `updated_date` | Last update timestamp |
| `ship_to_address.name` | `ship_to_address` | Shipping address |
| `order_lines` / `line_items` | `line_items` | PO line items (array) |
| `requisitioner.email` | `requisitioner` | Requisitioner email |
| `buyer.email` | `buyer` | Buyer email |

## API Endpoints Expected

### Coupa API
- **GET** `/api/purchase_orders`
  - Query params: `status`, `updated_at[gt_or_eq]`, `limit`
  - Returns: Array of PO objects

### ManagerPlus API
- **GET** `/api/purchase-orders?po_number={number}`
  - Returns: Array of matching POs (or empty array)

- **POST** `/api/purchase-orders`
  - Body: PO object (JSON)
  - Returns: Created PO with ID

- **PUT** `/api/purchase-orders/{id}`
  - Body: PO object (JSON)
  - Returns: Updated PO

## Error Handling

The workflow includes error handling:
- Non-critical errors won't stop the batch processing
- Failed POs are logged but don't affect other POs
- Network errors are caught and logged
- The next scheduled run will retry any missed updates

## Monitoring and Logs

To monitor the workflow:
1. Go to "Executions" in n8n
2. View execution history and results
3. Check for any failed executions
4. Review the "Format Result" node output for sync details

Each successful sync logs:
- `success`: true/false
- `po_number`: The PO number processed
- `action`: "created" or "updated"
- `managerplus_id`: The ID in ManagerPlus
- `timestamp`: When the sync occurred

## Customization for Your Environment

### Adjust for Different API Schemas

If your Coupa or ManagerPlus API differs from the standard schema:

1. **Update field paths** in "Normalize Coupa Data" node
2. **Modify JSON body** in "Create PO" and "Update PO" nodes
3. **Adjust query parameters** in API request nodes

### Add Additional Fields

To sync additional fields:
1. Add assignments in "Normalize Coupa Data" node
2. Include fields in the JSON body of "Create/Update PO" nodes

### Change Sync Frequency

- **More frequent**: Decrease `minutesInterval` (minimum: 1 minute)
- **Less frequent**: Increase `minutesInterval` or use hourly/daily intervals
- **On-demand**: Replace Schedule Trigger with Webhook or Manual trigger

## Troubleshooting

### Workflow Not Running
- Check if workflow is activated (toggle in top-right)
- Verify n8n instance is running
- Check execution logs for errors

### Authentication Errors
- Verify API credentials are configured correctly
- Test credentials with manual API calls
- Check credential names match the workflow (ID: 1 and 2)

### POs Not Syncing
- Check Coupa API response format
- Verify field mappings in "Normalize Coupa Data"
- Review "Check PO Exists" query logic
- Ensure ManagerPlus API endpoints match expected format

### Duplicate POs Created
- Verify the "Check PO Exists" query uses correct field (`po_number`)
- Ensure ManagerPlus returns proper response format
- Check IF node logic in "PO Exists?" decision

## Performance Considerations

- **Batch Size**: Currently processes 1 PO at a time for reliability
  - Increase if your APIs support concurrent requests

- **API Rate Limits**: Be aware of rate limits
  - Adjust polling frequency if hitting limits
  - Consider implementing exponential backoff

- **Large PO Volumes**: For 100+ POs per sync
  - Consider pagination in Coupa API request
  - Monitor execution time and memory usage

## Future Enhancements

Potential improvements:
- Add retry logic for failed API calls
- Implement detailed error notifications (email/Slack)
- Add data validation before sync
- Create audit log of all changes
- Support for PO line item-level synchronization
- Bi-directional sync (if needed in future)
- Archive/soft-delete handling for cancelled POs

## Support and Maintenance

For issues or questions:
1. Check n8n execution logs
2. Review this README for troubleshooting steps
3. Verify API endpoints and credentials
4. Test individual nodes in isolation

## License

This workflow is provided as-is for integration purposes.

---

# AWS Secrets Manager Retrieval

This n8n workflow provides a REST API endpoint to retrieve secrets from AWS Secrets Manager. It supports both production and test environments with different AWS credentials.

## Overview

The workflow:
- Exposes a webhook endpoint that accepts POST requests
- Receives a secret name and optional environment parameter
- Retrieves the secret from AWS Secrets Manager using appropriate credentials
- Returns the secret data as a JSON response
- Handles both JSON and text-based secrets

## Workflow Files

**aws-secrets-manager-simple.json** (Recommended)
- Single workflow with embedded AWS credentials
- Uses AWS Signature V4 signing in a Code node
- Simpler setup, no external credential configuration needed
- Self-contained and easier to deploy

## Prerequisites

- n8n Community Edition (or higher)
- AWS account with Secrets Manager access
- AWS credentials with `secretsmanager:GetSecretValue` permission

## Setup Instructions

### 1. Import the Workflow

1. Open your n8n instance
2. Click on "Workflows" in the left sidebar
3. Click "Import from File"
4. Select `aws-secrets-manager-simple.json`
5. The workflow will be imported with all nodes configured

### 2. Configure AWS Credentials

The credentials need to be added in the "Prepare AWS Request" Code node:

1. Open the workflow in n8n
2. Click on the "Prepare AWS Request" node
3. Replace the placeholder credentials with your actual AWS credentials

See `CREDENTIALS.md` (not in version control) for the actual credential values.

**Placeholder format in the code:**
```javascript
const awsCredentials = environment === 'test'
  ? {
      region: 'us-east-2',
      accessKeyId: 'YOUR_TEST_AWS_ACCESS_KEY_ID',
      secretAccessKey: 'YOUR_TEST_AWS_SECRET_ACCESS_KEY'
    }
  : {
      region: 'us-east-2',
      accessKeyId: 'YOUR_PROD_AWS_ACCESS_KEY_ID',
      secretAccessKey: 'YOUR_PROD_AWS_SECRET_ACCESS_KEY'
    };
```

> **Security Note:**
> - Never commit actual AWS credentials to version control
> - For production use, consider using environment variables or n8n's credential system
> - Store your actual credentials in a secure location (password manager, etc.)
> - The actual credentials are stored in `CREDENTIALS.md` which is gitignored

### 3. Activate the Workflow

1. Click "Active" toggle in the top-right corner
2. Note the webhook URL (will be displayed in the Webhook node)
3. The endpoint is now ready to receive requests

## API Usage

### Endpoint

```
POST https://your-n8n-instance.com/webhook/get-secret
```

### Request Format

**Body (JSON):**
```json
{
  "secret_name": "your-secret-name",
  "environment": "prod"  // Optional: "prod" (default) or "test"
}
```

### Response Format

**Success Response:**
```json
{
  "success": true,
  "secret_name": "your-secret-name",
  "environment": "prod",
  "data": {
    "username": "admin",
    "password": "secret123",
    "api_key": "abc123xyz"
  },
  "version_id": "12345678-1234-1234-1234-123456789abc",
  "created_date": "2025-11-06T00:00:00.000Z"
}
```

**Error Response:**
```json
{
  "success": false,
  "error": "ResourceNotFoundException: Secret not found",
  "secret_name": "non-existent-secret",
  "environment": "prod"
}
```

## Example Usage

### Using cURL

```bash
# Get production secret
curl -X POST https://your-n8n-instance.com/webhook/get-secret \
  -H "Content-Type: application/json" \
  -d '{"secret_name": "database-credentials", "environment": "prod"}'

# Get test secret
curl -X POST https://your-n8n-instance.com/webhook/get-secret \
  -H "Content-Type: application/json" \
  -d '{"secret_name": "api-keys", "environment": "test"}'
```

## Security Considerations

### Important Security Notes

1. **Credential Protection**
   - The workflow has placeholder credentials that need to be replaced
   - For production, use environment variables or n8n's credential system
   - Rotate credentials regularly

2. **Webhook Security**
   - The workflow is configured with `"callerPolicy": "any"` for testing
   - For production, enable authentication on the webhook
   - Consider IP whitelisting or API key authentication

3. **IAM Permissions**
   - AWS credentials should have minimal permissions
   - Only grant `secretsmanager:GetSecretValue` permission
   - Restrict access to specific secrets using resource ARNs

## Troubleshooting

### Common Issues

**"Invalid Signature" Error**
- Verify access key and secret key are correct
- Ensure the region matches your AWS Secrets Manager region (us-east-2)
- Verify system time is synchronized

**"ResourceNotFoundException"**
- Verify the secret name is correct (case-sensitive)
- Ensure the secret exists in the specified region

**"AccessDeniedException"**
- Verify IAM user/role has `secretsmanager:GetSecretValue` permission
- Check resource-based policies on the secret

## License

This workflow is provided as-is for integration purposes.
