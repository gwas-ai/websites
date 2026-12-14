# Email operations
Send a uniquely titled test from an external mailbox to each alias. Search connected Gmail for subject:"GWAS alias test"; distinguish SENT-only from INBOX and inspect recipient and delivery headers when available. Record only aggregate status in the private registry, never mailbox content on public pages. Six earlier tests were SENT-only. No incoming delivery confirmed yet.
## Authentication preparation
Preserve MX smtp.google.com priority 1 and SPF v=spf1 include:_spf.google.com ~all. In Google Admin > Apps > Google Workspace > Gmail > Authenticate email, generate a 2048-bit DKIM key, obtain the exact selector and TXT value, publish after DNS cutover, then start authentication. Verify external message headers. Prepare DMARC _dmarc TXT v=DMARC1; p=none; initially, add reporting only to a verified mailbox; review before enforcing. No DNS or Admin settings changed.
## Deployment
Manual GitHub workflow requires a narrowly scoped Cloudflare Workers Scripts Edit token in CLOUDFLARE_API_TOKEN secret and account ID in CLOUDFLARE_ACCOUNT_ID variable. Workflow must be available on default branch before manual dispatch. No secrets committed.
