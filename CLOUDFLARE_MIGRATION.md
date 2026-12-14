# Cloudflare migration preflight — 2026-12-13

Cloudflare zone pending; 15 imported DNS records; no Workers. Plugin inherits Allow low-risk actions and grants DNS, zone, Workers and Access write scopes; writes untested.

## Preserve
- MX apex smtp.google.com priority 1; SPF apex v=spf1 include:_spf.google.com ~all; DNS only.
- Missing imported GitHub organization verification TXT _gh-gwas-ai-o.gwas.ai: copy from Porkbun before cutover.
- No DKIM/DMARC found in either listed zone; check Google Admin and configure separately.
- Keep docs@gwas.ai alias, retire website only.

## Cutover sequence
1. Stage and test replacement Worker on preview URL; verify GitHub CI.
2. Reconcile all DNS records, preserve verification and mail records; retain old web origins until replacement is ready.
3. Existing registrar DS key tag 2371 conflicts with disabled Cloudflare DNSSEC. Remove old DS and wait for parent DS cache expiry; verify absence before nameserver change.
4. Replace Porkbun nameservers with brady.ns.cloudflare.com and ollie.ns.cloudflare.com. Verify activation, DNS, HTTPS and inbound/outbound mail.
5. Bind replacement Worker to root/www, retire docs CNAME and legacy hosting only after verification; retain rollback plan.
6. Enable Cloudflare DNSSEC and publish new DS at Porkbun; verify chain.

No production changes made during preflight. Existing nameservers: curitiba.ns.porkbun.com, fortaleza.ns.porkbun.com, maceio.ns.porkbun.com, salvador.ns.porkbun.com.
