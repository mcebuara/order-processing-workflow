# Order Processing Workflow - Complete Setup Guide

## Overview
This workflow automates the complete order processing pipeline from email receipt to invoice generation and archiving.

## Architecture Flow
```
Email → PDF Parsing → Customer Lookup/Create → Order Creation → 
Human Review → Approval → Invoice & Delivery Note Generation → 
Email Sending → Dropbox Archiving → Success Logging
```

---

## 1. Prerequisites & API Setup

### 1.1 n8n Installation
**Self-hosted (Recommended):**
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

**Cloud:** Sign up at https://n8n.cloud

### 1.2 Email Configuration (IMAP)
Configure your email credentials in n8n:
- **Settings → Credentials → Add Credential → IMAP**
- Host: `imap.gmail.com` (or your provider)
- Port: `993`
- Security: SSL/TLS
- User: your-email@domain.com
- Password: App-specific password (for Gmail)

**Gmail Setup:**
1. Enable 2FA in Google Account
2. Generate App Password: https://myaccount.google.com/apppasswords
3. Use the 16-character password in n8n

### 1.3 Docparser Setup
1. Sign up at https://docparser.com
2. Create a new parser for order PDFs
3. Configure parsing rules:
   - Customer name
   - Customer email
   - Customer address
   - Order number
   - Order date
   - Line items (table extraction)
   - Total amount
   - Tax amount
   - Currency
4. Get your API key: Settings → API
5. Get your Parser ID from the parser URL

**n8n Credential Configuration:**
- **Type:** HTTP Basic Auth
- **Name:** Docparser API
- **User:** Your Docparser API key
- **Password:** (leave empty or use API key again)

### 1.4 Easybill API Setup
1. Login to Easybill: https://easybill.de
2. Navigate to Settings → API
3. Generate API key
4. Note your API endpoint (usually `https://api.easybill.de/rest/v1`)

**n8n Credential Configuration:**
- **Type:** HTTP Header Auth
- **Name:** Easybill API
- **Header Name:** `Authorization`
- **Value:** `Bearer YOUR_API_KEY`

### 1.5 Dropbox Setup
1. Create Dropbox App: https://www.dropbox.com/developers/apps
2. Choose "Scoped access" → "Full Dropbox"
3. Generate access token
4. Create folders structure:
   - `/invoices`
   - `/delivery-notes`

**n8n Credential Configuration:**
- **Type:** Dropbox API
- **Access Token:** Your generated token

### 1.6 SMTP Configuration (Email Sending)
- **Type:** SMTP
- **Host:** smtp.gmail.com (or your provider)
- **Port:** 587
- **Security:** STARTTLS
- **User:** your-email@domain.com
- **Password:** App-specific password

---

## 2. Review Interface Options

### Option A: Retool (Recommended)
**Setup:**
1. Sign up at https://retool.com
2. Create new app "Order Review"
3. Add Easybill as a resource (REST API)
4. Create components:
   - **Table:** Display pending orders
   - **Form:** Show order details
   - **Buttons:** Approve/Reject
   - **Text inputs:** Edit fields if needed

**Sample Retool Query:**
```javascript
// Get pending orders
const pendingOrders = await retoolContext.db.query({
  resourceName: 'n8n_webhook',
  query: `SELECT * FROM reviews WHERE status = 'pending_review'`
});

return pendingOrders;
```

**Approval Webhook Call (from Retool):**
```javascript
// On Approve button click
await fetch('https://your-n8n-instance.com/webhook/order-approval', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    processingId: table1.selectedRow.processingId,
    orderId: table1.selectedRow.orderId,
    status: 'approved',
    customerEmail: table1.selectedRow.customerEmail,
    items: table1.selectedRow.items,
    approvedBy: current_user.email,
    approvedAt: new Date().toISOString()
  })
});

showAlert('Order approved and sent for processing', 'success');
```

### Option B: Airtable Interface
**Setup:**
1. Create Airtable base with tables:
   - **Orders** (for review queue)
   - **Processed** (for completed orders)
2. Fields in Orders table:
   - Processing ID (text)
   - Order ID (number)
   - Customer Name (text)
   - Customer Email (email)
   - Order Date (date)
   - Items (long text/JSON)
   - Total Amount (currency)
   - Status (single select: Pending/Approved/Rejected)
   - Reviewer (collaborator)
3. Create Interface with:
   - Gallery/List view of pending orders
   - Detail view with approve/reject buttons
   - Automation to call n8n webhook on status change

**Airtable Automation:**
```javascript
// When Status changes to "Approved"
let config = {
  url: 'https://your-n8n-instance.com/webhook/order-approval',
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    processingId: input.config().processingId,
    orderId: input.config().orderId,
    status: 'approved',
    customerEmail: input.config().customerEmail,
    items: JSON.parse(input.config().items),
    approvedBy: input.config().reviewer
  })
};

let response = await fetch(config.url, config);
```

### Option C: Custom Lightweight App
**Simple HTML/JavaScript Interface:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Order Review</title>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
</head>
<body>
    <div id="app">
        <h1>Pending Orders</h1>
        <div id="orders"></div>
    </div>
    
    <script>
        const API_URL = 'https://your-n8n-instance.com/webhook';
        
        async function loadOrders() {
            // Fetch from your database or API
            const response = await axios.get(`${API_URL}/get-pending-orders`);
            displayOrders(response.data);
        }
        
        async function approveOrder(order) {
            await axios.post(`${API_URL}/order-approval`, {
                processingId: order.processingId,
                orderId: order.orderId,
                status: 'approved',
                customerEmail: order.customerEmail,
                items: order.items,
                approvedBy: 'user@example.com'
            });
            alert('Order approved!');
            loadOrders();
        }
        
        function displayOrders(orders) {
            const container = document.getElementById('orders');
            container.innerHTML = orders.map(order => `
                <div class="order-card">
                    <h3>Order ${order.orderNumber}</h3>
                    <p>Customer: ${order.customerName}</p>
                    <p>Total: ${order.totalAmount} ${order.currency}</p>
                    <button onclick="approveOrder(${JSON.stringify(order)})">Approve</button>
                    <button onclick="rejectOrder(${JSON.stringify(order)})">Reject</button>
                </div>
            `).join('');
        }
        
        loadOrders();
    </script>
</body>
</html>
```

---

## 3. Importing the Workflow

1. **Login to n8n**
2. **Create New Workflow**
3. **Click the three dots (⋮) → Import from File**
4. **Paste the JSON** from the workflow artifact
5. **Save the workflow**

---

## 4. Configuration Steps

### 4.1 Update Docparser URLs
Replace `YOUR_PARSER_ID` in these nodes:
- "Upload PDF to Docparser": Line 50
- "Get Parsed Data from Docparser": Line 80

### 4.2 Update Review Interface URL
In "Send to Review Interface" node:
- Replace `https://your-retool-app.retool.com/api/reviews`
- With your actual Retool/Airtable/Custom app endpoint

### 4.3 Configure Webhook URL
1. Open "Webhook - Wait for Approval" node
2. Copy the webhook URL
3. Use this URL in your review interface for approval callbacks

### 4.4 Update Email Filters (Optional)
In "Email Trigger - Monitor Incoming Orders":
- Modify `subject` filter to match your order emails
- Add sender filters if needed
- Adjust polling frequency

### 4.5 Configure Dropbox Paths
Modify paths in:
- "Upload Invoice to Dropbox": `/invoices/` prefix
- "Upload Delivery Note to Dropbox": `/delivery-notes/` prefix

---

## 5. Testing the Workflow

### 5.1 Test Mode
1. **Activate Workflow** (toggle in top right)
2. **Send Test Email** with PDF attachment
3. **Monitor Execution** in n8n execution log
4. **Check Each Step:**
   - Email received
   - PDF uploaded to Docparser
   - Data parsed correctly
   - Customer found/created in Easybill
   - Order created
   - Review interface received data

### 5.2 Manual Execution
1. Click **"Execute Workflow"** button
2. Select **"Email Trigger"** as start node
3. Use test data for manual runs

### 5.3 Debug Tips
- Enable **"Save Manual Executions"** in workflow settings
- Check **execution logs** for each node
- Use **"Execute Node"** for testing individual steps
- Review **error messages** in Error Handler node

---

## 6. Error Handling

### 6.1 Built-in Error Handling
The workflow includes:
- PDF validation checks
- Customer creation fallbacks
- Error logging
- Email notifications on failures

### 6.2 Common Issues

**Issue:** Docparser timeout
**Solution:** Increase wait time in "Wait for Parsing" node (default 30s)

**Issue:** Customer not found in Easybill
**Solution:** Workflow auto-creates customer; check customer creation node logs

**Issue:** Webhook not receiving approvals
**Solution:** 
- Verify webhook URL in review interface
- Check n8n webhook settings allow external calls
- Test webhook with curl:
```bash
curl -X POST https://your-n8n-instance.com/webhook/order-approval \
  -H "Content-Type: application/json" \
  -d '{"orderId": 123, "status": "approved"}'
```

**Issue:** Dropbox upload fails
**Solution:** Check token permissions and folder exists

---

## 7. Monitoring & Logging

### 7.1 View Executions
- Navigate to **Executions** tab in n8n
- Filter by status: Success/Error/Running
- View detailed execution data for each run

### 7.2 Set Up Alerts
Add email notifications for critical errors:
1. Add **Send Email** node after Error Handler
2. Configure recipient as admin email
3. Include error details in email body

### 7.3 Performance Monitoring
Track these metrics:
- Processing time per order
- Success rate
- Error frequency by node
- Approval time (webhook receipt delay)

---

## 8. Security Best Practices

1. **Use Environment Variables** for API keys (n8n supports this)
2. **Restrict Webhook Access** with authentication tokens
3. **Enable HTTPS** for all API calls
4. **Regular Credential Rotation** (every 90 days)
5. **Audit Logs** - review execution logs weekly
6. **Limit IMAP Access** - use dedicated email account
7. **Dropbox Permissions** - use scoped access tokens

---

## 9. Optimization Tips

### 9.1 Performance
- **Batch Processing:** Group multiple emails before processing
- **Caching:** Store customer lookups temporarily
- **Async Operations:** Use webhooks for long-running tasks
- **Retry Logic:** Add retry nodes for API failures

### 9.2 Cost Optimization
- **Reduce Polling:** Increase email check interval
- **Optimize Docparser:** Use cheaper parsing options
- **Dropbox Tier:** Monitor storage usage

---

## 10. Scaling Considerations

### For High Volume (100+ orders/day):
1. **Use n8n Queue Mode** for parallel processing
2. **Add Database** for review queue (PostgreSQL)
3. **Load Balancing** for webhook endpoints
4. **Separate Workflows** for different order types
5. **Add Redis** for caching customer data

---

## 11. Maintenance Checklist

**Daily:**
- Check error logs
- Monitor pending reviews

**Weekly:**
- Review execution performance
- Clear old execution data
- Verify integrations still working

**Monthly:**
- Update n8n version
- Review and optimize workflow logic
- Audit API usage and costs
- Test disaster recovery

---

## 12. Support & Troubleshooting

### Getting Help
- n8n Community: https://community.n8n.io
- Docparser Support: support@docparser.com
- Easybill Support: https://easybill.de/support

### Logs Location
- n8n logs: `~/.n8n/logs/`
- Execution data: n8n UI → Executions
- Error traces: Error Handler node output

### Backup Strategy
**Export Workflow:**
1. Open workflow
2. Click ⋮ → Download
3. Save JSON file securely

**Backup Schedule:** Weekly automated backups recommended

---

## 13. Webhook Endpoint Reference

### Order Approval Webhook
**URL:** `https://your-n8n-instance.com/webhook/order-approval`

**Method:** POST

**Request Body:**
```json
{
  "processingId": "ORD-1234567890",
  "orderId": "12345",
  "status": "approved",
  "customerEmail": "customer@example.com",
  "items": [
    {
      "name": "Product A",
      "quantity": 2,
      "price": 29.99
    }
  ],
  "approvedBy": "reviewer@company.com",
  "approvedAt": "2025-01-15T10:30:00Z",
  "notes": "Optional approval notes"
}
```

**For Rejection:**
```json
{
  "processingId": "ORD-1234567890",
  "orderId": "12345",
  "status": "rejected",
  "reason": "Duplicate order",
  "rejectedBy": "reviewer@company.com"
}
```

---

## 14. Customization Options

### Add SMS Notifications
Install **Twilio node** and add after invoice creation

### Multi-language Support
Modify email templates and add language detection

### Custom Approval Rules
Add **IF nodes** for automatic approval based on:
- Order amount thresholds
- Customer history
- Product categories

### Integration Extensions
- Add **Slack** notifications
- Connect **Google Sheets** for reporting
- Integrate **Zapier** for additional automations

---

## Questions or Issues?
Contact the workflow developer or refer to the n8n documentation at https://docs.n8n.io