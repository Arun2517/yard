# YARD enquiry delivery integration

The standalone website has no email API or backend endpoint configured. The Contact form therefore does not send email or upload reference files.

Customers can prepare an editable `mailto:` draft addressed to `yardbsc@gmail.com`, or open a WhatsApp draft to YARD. Both hand-offs require the customer to review and send; the browser does not confirm delivery. Reference images are previewed locally and are not attached automatically.

To enable secure server-side email delivery later, add a maintained HTTPS endpoint (for example, `/api/enquiries`) and configure a trusted email provider on the server. Keep provider credentials in server-side environment variables; never place SMTP passwords, API keys or credentials in browser JavaScript. The endpoint should validate fields and image MIME types/sizes, apply spam and rate limits, handle consent and retention, and return an explicit success response only after the provider accepts the message. Only then should the page show a sent confirmation. Any file upload requires the same configured endpoint and a documented storage/retention policy.
