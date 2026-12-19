# Veeam v13.2 seed builder

A single web page that builds the answer files for an unattended Veeam v13.2
appliance install. It produces either a `cidata.iso` seed disc or the Base64
`guestinfo` keys for a vSphere VM. It covers Backup & Replication (installer ISO
or OVA), Enterprise Manager, and the Infrastructure Appliance with its three
roles.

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
| `meta-data` | Always | Instance ID and hostname. With guestinfo it also carries the network settings |
| `network-config` | When adapters are set up, on a seed disc | One section per network adapter: address, gateway, DNS. Adapters are found by MAC address, which is what Veeam documents, or by interface name |
| `user-data` | Always | Time zone, appliance role, accounts, multi-factor settings, recovery token, NTP, license |

The seed disc is an ISO9660 image with Joliet and Rock Ridge extensions and the
volume label `CIDATA`, built in JavaScript in the page.

With guestinfo, Stage 2 travels in four VM advanced parameters
(`guestinfo.userdata`, `guestinfo.metadata` and an `.encoding` entry for each).
Network settings go inside the metadata. Stage 1 cannot use guestinfo, so for an
installer ISO the page also builds a small `cidata.iso` that holds only the
autoinstall file.

Sections the page has no fields for (`domain`, `users`, `highAvailability`,
`externalManagersInstallation`, MFA secret keys) can be added through the JSON
override.

The page has a built-in guide at the bottom. It covers the two stages, each
delivery route, the problems with matching adapters by MAC address on vSphere,
and troubleshooting.

## Bulk builds and text-only sites

**Bulk build** takes a CSV with one appliance per row (a template is provided)
and produces one plain-text deployment sheet: settings, generated passwords,
steps, and either the guestinfo values or the commands to build each seed disc.

For installer ISO appliances on vSphere, Bulk build also saves three Terraform
files (`main.tf`, `site.auto.tfvars`, `appliances.auto.tfvars.json`) that create
every VM in the CSV, attach the ISOs and set the guestinfo values. A second
`terraform apply -var finished=true` clears the values and removes the CD
drives. The definition validates against the `vmware/vsphere` provider but has
not been run against a real vCenter.

For sites where no files can be sent in, every disc the page can download can
also be built from a few Linux commands (`xorriso` or `genisoimage`), shown
under each download button and included in the bulk sheet.

## Links

- **Stage 1 disc by link.** `https://veeam-seed-builder.netlify.app/#stage1=via`
  opens the page and downloads the Stage 1 disc for that appliance (`via`, `vsa`
  or `em`). Add `&mode=reinstall` or, for the Infrastructure Appliance,
  `&singledisk=1`.
- **Ready-made files.** The same discs are in [`stage1/`](stage1/), for example
  `https://veeam-seed-builder.netlify.app/stage1/veeam-stage1-via-install.iso`,
  with checksums in `stage1/SHA256SUMS`. They hold one small autoinstall file
  and no passwords.
- **Configuration by link.** "Copy a link instead" in Save configuration puts
  the prepared settings in the link itself, without passwords or license.

## Handing a configuration to someone else

**Save configuration** writes a small JSON file with the settings you have
prepared. It never includes the passwords, the recovery token or the license. You can add a note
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
  form. Detach and delete the disc, or shut the VM down and remove the four
  `guestinfo` keys, once the appliance is up.
- **Store the passwords as hashes** writes a salted SHA-512 crypt hash with
  `isPasswordCrypted` in place of each password, so the disc, the guestinfo
  value and the Terraform files hold nothing a reader can sign in with. The
  hash is worked out in the page and was checked against OpenSSL. The recovery
  token and the license cannot be hashed. Try it on one appliance first.
- An optional authenticator secret (`mfaSecretKey`) per account, with a QR code
  to scan into an authenticator app. It cannot be hashed.
- Bulk build shows dots in place of passwords, tokens and encoded user data
  until you choose to show them. Copy and Save always give the real text. With
  hashing on, the passwords go on a separate credentials sheet.

## Deploying your own copy

The site is the repository root. On Netlify, connect the repository and leave
the build command empty. `netlify.toml` sets the publish directory and the
security headers.

## References

- [Installing Veeam Software Appliance in Unattended Mode](https://helpcenter.veeam.com/docs/vbr/userguide/deployment_linux_automated_deployment.html?ver=13)
- [Answer File Parameters, Software Appliance](https://helpcenter.veeam.com/docs/vbr/userguide/deployment_linux_silent_deploy_answer_file.html?ver=13)
- [Answer File Parameters, Infrastructure Appliance](https://helpcenter.veeam.com/docs/vbr/userguide/linux_infrastructure_appliance_answer_file.html)
- [Veeam Software Appliance v13.2: unattended deployment](https://community.veeam.com/blogs-and-podcasts-57/veeam-software-appliance-v13-2-unattended-deployment-14427), community post
- [cloud-init VMware datasource](https://docs.cloud-init.io/en/latest/reference/datasources/vmware.html)

## Credits

This tool draws on Veeam's documentation and the community post listed above,
and on these projects. None of their authors made, reviewed or endorse it.

- [Veeam Appliance Answer File Generator](https://github.com/tinto1970/VEEAM-pscripts/tree/main/VeeamApplianceAnswerFileGenerator)
  by Alessandro Tinivelli ([write-up](https://blog.tinivelli.com/veeam-appliance-answer-file-generator/)).
  Another offline, single-page generator. The authenticator QR codes here
  follow its lead, and it goes further on accounts: additional users and API
  keys.
- [BaptisteTellier/autodeploy](https://github.com/BaptisteTellier/autodeploy)
  by Baptiste Tellier customizes the appliance ISO itself with kickstart. It was
  the reference for which settings an unattended install needs, and suits
  builds before 13.2 and settings the answer file cannot reach.
- [cloud-init](https://docs.cloud-init.io/en/latest/reference/datasources/vmware.html),
  whose VMware datasource documents the guestinfo keys.
- [IBM Plex](https://github.com/IBM/plex) Sans and Mono, the embedded typefaces.
- [QR Code Generator](https://github.com/kazuhikoarase/qrcode-generator) by
  Kazuhiko Arase (MIT), embedded to draw the authenticator QR codes. QR Code is
  a registered trademark of DENSO WAVE INCORPORATED.

## License

MIT. See [LICENSE](LICENSE).

The page embeds IBM Plex Sans and IBM Plex Mono, which are licensed under the
[SIL Open Font License 1.1](https://openfontlicense.org).

Veeam is a trademark of Veeam Software.
