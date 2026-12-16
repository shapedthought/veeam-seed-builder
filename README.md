# Veeam v13.2 seed builder

A single web page that builds the answer files for an unattended Veeam v13.2
appliance install. It produces either a `cidata.iso` seed disc or the Base64
`guestinfo` keys for a vSphere OVA.

**Unofficial.** This is a community tool. It is not a Veeam product, and Veeam
Software does not endorse or support it. Check the generated files before you
use them on a production system.

## Use it

- **Online:** <https://veeam-seed-builder.netlify.app>
- **Offline:** download `index.html` and open it in a browser. It is one
  self-contained file with no dependencies, so it works on an air-gapped host.

Everything is generated in the browser. The page makes no network requests, and
the hosted copy sends a content security policy that blocks them outright (see
`netlify.toml`).

## What it writes

| File | When | Contents |
| --- | --- | --- |
| `veeam-vbr-autoinstall.json`, `veeam-em-autoinstall.json` or `veeam-proxy-autoinstall.json` | Installer ISO roles | Stage 1 install mode |
| `meta-data` | Always on a seed disc | Hostname |
| `network-config` | Static addressing | Address, gateway, DNS |
| `user-data` | Always | Accounts, multi-factor settings, NTP, license |

The seed disc is an ISO9660 image with Joliet and Rock Ridge extensions and the
volume label `CIDATA`, built in JavaScript in the page.

## Handing a configuration to someone else

**Save configuration** writes a small JSON file with the settings you have
prepared. It never includes the passwords or the license. You can add a note
for the person finishing the job and lock some or all of the prepared settings.
They open the page, choose **Load configuration**, set the passwords and
license, and build.

The lock guards against accidental changes. The recipient can switch it off, so
it is not a security control.

## Passwords

- Both account passwords are generated fresh each time the page loads.
- They are checked against the DISA STIG rules Veeam enforces: 15 or more
  characters, upper and lower case, a digit, a symbol, and no more than 4
  characters of one kind in a row.
- The seed disc and the `guestinfo.userdata` key hold the passwords in readable
  form. Detach and delete the disc, or remove the key, once the appliance is up.

## Deploying your own copy

The site is the repository root. On Netlify, connect the repository and leave
the build command empty. `netlify.toml` sets the publish directory and the
security headers.

## License

MIT. See [LICENSE](LICENSE).

The page embeds IBM Plex Sans and IBM Plex Mono, which are licensed under the
[SIL Open Font License 1.1](https://openfontlicense.org).

Veeam is a trademark of Veeam Software.
