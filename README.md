# Cold Email Infrastructure Checklist

The complete setup checklist for cold email that actually lands in the inbox —
domains, DNS authentication, mailboxes, warmup, sending limits, and monitoring.
By [Muhammad Abdullah Khan](https://www.linkedin.com/in/muhammad-abdullah-khan-deliverability),
Email Deliverability Engineer.

> Free companion tool: [Email Auth Checker](https://abdullah-delivers.github.io/email-auth-checker/)
> — check SPF, DKIM, DMARC, MX and blacklists for any domain in seconds.

## 1. Domains
- [ ] Use secondary domains for cold outreach — never your main company domain
- [ ] Buy domains that look like your brand (getbrand.com, trybrand.com, brandhq.com)
- [ ] Keep registrant details consistent and real
- [ ] Set up a simple website or redirect on each domain (looks legitimate to filters)
- [ ] Plan capacity: roughly 2–3 mailboxes per domain, 30–50 cold emails/day per mailbox

## 2. DNS authentication (the non-negotiables)
- [ ] **SPF** — one record only, under 10 DNS lookups, end with `~all` while testing, `-all` when stable
- [ ] **DKIM** — 2048-bit key, custom selector, turned ON in your provider (Google/Microsoft)
- [ ] **DMARC** — start `p=none` with `rua=` reporting, read reports, then `p=quarantine`, then `p=reject`
- [ ] **MX** — correct records for your mailbox provider
- [ ] Custom tracking domain (CNAME) in Instantly/Smartlead — never the shared default
- [ ] Verify everything with the [Email Auth Checker](https://abdullah-delivers.github.io/email-auth-checker/) before sending

## 3. Mailboxes
- [ ] Real-looking names and profile photos
- [ ] Signature with name, role, company, and a real website link
- [ ] 2FA / app passwords configured for your sending tool
- [ ] Test send + reply between mailboxes before warmup

## 4. Warmup
- [ ] Warm every new mailbox 14–21 days before cold sending
- [ ] Start low, ramp gradually (warmup pool + real conversations)
- [ ] Keep warmup ON even after campaigns start
- [ ] Watch spam-folder rate in warmup — fix DNS first if it climbs

## 5. Sending discipline
- [ ] 30–50 cold emails/day per mailbox, spread across the day
- [ ] Rotate mailboxes and domains (inbox rotation)
- [ ] Plain text or light HTML, one link maximum, no attachments in first touch
- [ ] Personalization beyond first name — relevance beats volume
- [ ] Verify lead lists before sending (bounces kill domains)
- [ ] Stop sequences on reply; honor unsubscribes immediately

## 6. Monitoring (weekly)
- [ ] Google Postmaster Tools: domain reputation + spam rate (keep under 0.3%)
- [ ] Blacklist check: Spamhaus, SURBL, URIBL
- [ ] DMARC aggregate reports: who is sending as you, who is failing alignment
- [ ] Bounce rate under 2%, complaint rate near zero
- [ ] Re-run the [Email Auth Checker](https://abdullah-delivers.github.io/email-auth-checker/) after any DNS change

## 7. When emails land in spam
1. Check authentication first (SPF/DKIM/DMARC alignment) — most common cause
2. Check blacklists — delist only after fixing the cause
3. Check Postmaster spam rate and domain reputation
4. Reduce volume, increase warmup, improve list quality
5. Retire burned domains; do not keep sending from them

## Need this done for you?
I audit and fix DNS/deliverability setups for outbound teams:
[Fiverr](https://www.fiverr.com/abdullah_inbox/fix-spf-dkim-dmarc-and-set-up-instantly-or-smartlead-deliverability)
· [LinkedIn](https://www.linkedin.com/in/muhammad-abdullah-khan-deliverability)

## License
MIT — use it, share it, improve it.
