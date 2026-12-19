# Zero-Token cPanel SSL Auto-Deploy & Permanent CNAME Auto-DNS Guide

A lightweight reference architecture for automating **free Let's Encrypt Wildcard SSL certificates** (`domain.com` + `*.domain.com`) on shared cPanel / CloudLinux CageFS hosting **without sharing your cPanel credentials with external services** and **without manually updating `_acme-challenge` TXT records every 90 days**.

## Architecture Highlights
1. **Permanent CNAME Auto-DNS (`acme-dns` style):** Delegate `_acme-challenge.yourdomain.com` once via a static `CNAME` record so both Root and `*.Wildcard` challenges publish automatically at renewal.
2. **Zero-Token Local cPanel Pull:** Keep your cPanel API token strictly inside `~/.sslfree_cpanel.conf` (`chmod 600`, outside `public_html`) and install renewed certificates locally via `https://127.0.0.1:2083/execute/SSL/install_ssl`.
3. **Full Subdomain Discovery:** Automatically applies the renewed Wildcard SSL across your primary domain and all cPanel subdomains (`DomainInfo/list_domains`).

## Companion Free Online Tools & Guides
- [Permanent CNAME Auto-DNS Delegation Guide](https://sslfree.site/article.php?slug=permanent-cname-acme-dns-wildcard-ssl-auto-renewal-guide)
- [Live `_acme-challenge` CNAME, DNS TXT & CAA Checker (8.8.8.8 / 1.1.1.1)](https://sslfree.site/dns-txt-checker.php)
- [Free Wildcard SSL Generator (`*.domain.com`)](https://sslfree.site/free-wildcard-ssl.php)
- [Free 1-Year Auto-Renew SSL for cPanel](https://sslfree.site/free-1-year-ssl.php)
- [Free Live SSL Chain Checker (Port 443)](https://sslfree.site/ssl-checker.php)
