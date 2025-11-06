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
