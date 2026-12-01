# Packages for Synology DSM

Ready packages for Synology DSM 7 (x86_64): their `.spk` files are in this repository's
[Releases](https://github.com/algebur/synology-packages/releases); the package source for DSM's Package Center is
`index.json`, served by GitHub Pages.

| Package | What it does |
|---|---|
| CertRenew | Issues and renews DSM's Let's Encrypt certificate by DNS through Cloudflare's API, with no port 80, and installs it in DSM as its own certificate. |
| NetDisk | Attaches a network disk over iSCSI into a shared folder at every boot and keeps it there. |

## Install and update from DSM

1. Package Center → Settings → Package Sources → Add: name `algebur`, location
   `https://algebur.github.io/synology-packages/index.json`.
2. The packages show in Package Center under «Community»: Install, and later Update, as any other package. They carry
   no Synology signature, so DSM asks once per install or update to agree to a third-party package.

A single `.spk` from Releases can also be installed by hand: Package Center → Manual Install.

## Licences

CertRenew contains [acme.sh](https://github.com/acmesh-official/acme.sh) 3.1.7, unchanged (`acme.sh`,
`dnsapi/dns_cf.sh`, `deploy/synology_dsm.sh`), under the GNU General Public License v3: its text is in
[licenses/acme.sh-LICENSE.md](licenses/acme.sh-LICENSE.md) and in the package, its source at
<https://github.com/acmesh-official/acme.sh/tree/3.1.7>.

This project is not affiliated with or endorsed by Synology Inc. Synology and DSM are trademarks of Synology Inc.
