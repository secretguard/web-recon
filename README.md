<div align="center">

# web-recon

**List a site's subdomains, see where each one points, and test a page for clickjacking.**

Two small Bash scripts for the first hour of web reconnaissance, short enough to read and learn from.

[![Bash](https://img.shields.io/badge/bash-script-4EAA25?logo=gnubash&logoColor=white)](web-recon.sh)
[![Free OSINT guide](https://img.shields.io/badge/guide-OSINT%20step%20by%20step-dc2626)](https://sarathg.me/osint.html?utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon)
[![More free labs](https://img.shields.io/badge/more-free%20security%20labs-black)](https://labs.sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon)

</div>

![web-recon listing subdomains and their CNAME records in a terminal](https://user-images.githubusercontent.com/57167283/94853961-cb029580-0449-11eb-8dbe-d98d1bb29275.gif)

## What you can do with it

- **Find subdomains** of a domain from public sources, without touching the target's own servers.
- **See the CNAME record** behind each one, which shows the outside services a company relies on. A CNAME that points at a service nobody uses any more is worth a closer look, because it can lead to a subdomain takeover.
- **Check a page for clickjacking** by loading it in a frame and saving the proof of concept.

## Install

You need Linux with `apt` (Kali has everything in its repositories). The scripts use `assetfinder`, `dig` and `tput`, and the clickjacking check opens Firefox.

```bash
git clone https://github.com/secretguard/web-recon.git
cd web-recon
chmod +x *.sh
./install.sh                    # installs assetfinder
sudo apt install dnsutils       # only if `dig` is missing
```

## Use it

**Subdomains and CNAME records**

```bash
./web-recon.sh -d example.com
```

It lists the subdomains, looks up each CNAME, and asks whether to save each list. Saved results go in a folder named after the domain.

**Clickjacking**

```bash
./clickjacking.sh https://example.com
```

Firefox opens a test page with the site inside a frame. If you can see the site in the box, it can be framed. If the box is empty or shows an error, the site is probably blocking frames with `X-Frame-Options` or a `frame-ancestors` policy.

## What to do with the results

Finding names is the easy part. These free guides cover the next steps, with no sign-up:

| You want to | Read |
|---|---|
| Investigate a company or person from public sources | [OSINT guide](https://sarathg.me/osint.html?utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon) |
| Pick the right tool for each job | [60+ OSINT tools, sorted by task](https://sarathg.me/osint-tools.html?utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon) |
| Turn recon into a first valid report | [Bug bounty for beginners](https://sarathg.me/bugbounty.html?utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon) |
| Practise on something legal | [All free labs](https://labs.sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon) |

## Responsible use

Test only systems you own or have written permission to test. Check a bug bounty programme's scope before you start.

## Author

Built by [Sarath G](https://sarathg.me/?utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon), application security consultant and trainer. Not sure what to learn next? [Book a free 15-minute call](https://meet.sarathg.me/?type=scoping&focus=1&utm_source=github&utm_medium=referral&utm_campaign=readme-web-recon).

Bugs and ideas are welcome in [issues](https://github.com/secretguard/web-recon/issues).
