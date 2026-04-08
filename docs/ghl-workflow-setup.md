# GHL Workflow Setup — Elite Roofing

## Step 1 — Get Your Webhook URL from GHL

1. Log in to **GoHighLevel (VolumeUp GHL)**
2. Go to **Automation → Workflows → + New Workflow**
3. Name it: `FB Lead Capture — Elite Roofing`
4. Set Trigger: **Webhook**
5. Copy the generated **Webhook URL** — it looks like:
   `https://services.leadconnectorhq.com/hooks/<id>/webhook-trigger/<id>`

## Step 2 — Paste Webhook URL into netlify.toml

Open `netlify.toml` and replace `YOUR_GHL_WEBHOOK_URL` with the URL from Step 1:

```toml
[[notifications.webhooks]]
  event = "submission:created"
  url   = "https://services.leadconnectorhq.com/hooks/YOUR_ACTUAL_ID/webhook-trigger/YOUR_ACTUAL_ID"
  form  = "lead-form"
```

Also replace `YOUR_PIXEL_ID` in `index.html` and `thank-you.html` with your Facebook Pixel ID.

---

## GHL Workflow Actions

```
WORKFLOW NAME: FB Lead Capture — Elite Roofing

TRIGGER:
  Type: Webhook (Inbound)
  URL:  [your webhook URL from Step 1]

ACTION 1 — Create / Update Contact
  Map these incoming fields:
    first_name  → First Name
    last_name   → Last Name
    phone       → Phone
    email       → Email
    zip_code    → Custom Field: ZIP Code
    service     → Custom Field: Service Requested
    message     → Custom Field: Lead Notes

ACTION 2 — Add Tag
  Tag: fb-lead

ACTION 3 — Add Tag
  Tag: elite-roofing-lp

ACTION 4 — Send SMS to Contact
  Message:
  "Hi {{contact.first_name}}! This is Elite Roofing in Terre Haute.
   We received your request and a specialist will call you within 24 hours.
   Questions? Call us: (812) 234-7285. Reply STOP to unsubscribe."

ACTION 5 — Send Internal Notification Email
  To:      troy@eliteroofingth.com, caleb@ersth.com
  Subject: "🏠 New Roof Lead: {{contact.first_name}} {{contact.last_name}}"
  Body:
    Name:     {{contact.first_name}} {{contact.last_name}}
    Phone:    {{contact.phone}}
    Email:    {{contact.email}}
    ZIP:      {{custom.zip_code}}
    Service:  {{custom.service_requested}}
    Notes:    {{custom.lead_notes}}

ACTION 6 — Assign to User
  Assign to: Troy Clark (or designated rep)
```

---

## Netlify Dashboard (Alternative to netlify.toml)

If you prefer the UI:
1. Netlify Dashboard → Your Site → **Forms** tab
2. Click the `lead-form` form
3. **Form Notifications → Add notification → Outgoing Webhook**
4. Event: New form submission
5. URL: Paste your GHL webhook URL
6. Save

---

## Pre-Launch Checklist

- [ ] Replace `YOUR_GHL_WEBHOOK_URL` in `netlify.toml`
- [ ] Replace `YOUR_PIXEL_ID` in `index.html` AND `thank-you.html`
- [ ] GHL Workflow is Active (not Draft)
- [ ] Test form submission → confirm lead appears in GHL
- [ ] Confirm SMS sends to test contact
- [ ] Confirm notification email arrives at troy@eliteroofingth.com
