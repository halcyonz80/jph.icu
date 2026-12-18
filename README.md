# jph.icu

Static site for https://jph.icu, served by GitHub Pages from `main` (`/`).

DNS is managed in Cloudflare via Ansible (`beechacres/iac/ansible/projects/ansible-infra`,
`cloudflare_dns_records`): apex A/AAAA to GitHub Pages and `www` CNAME to
`halcyonz80.github.io`, all proxied through Cloudflare.
