---
title: "Installing a Grid Certificate on lxplus"
eyebrow: "CMS · Tutorial"
lead: "Convert a CERN Grid certificate from its bundled .p12 file into the PEM files that command-line tools expect, then create and inspect a VOMS proxy on lxplus."
summary: "Set up a Grid certificate and a CMS VOMS proxy on lxplus, from .p12 to a working voms-proxy-init."
description: "Step-by-step guide to installing a CERN Grid certificate on lxplus and creating a CMS VOMS proxy with voms-proxy-init."
date: 2026-12-08
og_type: article
tags: ["Grid certificate", "lxplus", "VOMS"]
---

## Background
Your Certificate Authority (e.g. the [CERN Grid CA](https://ca.cern.ch/ca/)) issues a single `.p12` / `.pfx` file containing both the certificate and the private key. Web browsers can import it directly, but command-line tools need two separate PEM files:

| File | Contents | Permissions |
|---|---|---|
| `~/.globus/usercert.pem` | Certificate (public) | `644` (may be world-readable) |
| `~/.globus/userkey.pem` | Private key (secret) | `400` or `600` (required) |

`voms-proxy-init` looks for these paths by default.

## 1. Copy the certificate to lxplus
Run on your **local machine**, replacing `username`:

```bash
ssh username@lxplus.cern.ch 'mkdir -p ~/.globus'
scp myCertificate.p12 username@lxplus.cern.ch:~/.globus/
```

All remaining steps run on **lxplus**.

## 2. Prepare the directory

```bash
cd ~/.globus
chmod 600 myCertificate.p12
```

The `.p12` file holds your private key, so only you should be able to read it.

## 3. Back up any previous certificate and key

```bash
mkdir -p backup-$$
for f in usercert.pem userkey.pem; do
  [ -f "$f" ] && mv -i "$f" backup-$$/
done
```

`$$` is the shell's process ID, used to give the backup a distinct name. Moving the old files also avoids "permission denied" when overwriting a `400` key. On a first-time setup, nothing is moved.

## 4. Convert to PEM

```bash
openssl pkcs12 -legacy -clcerts -nokeys -in myCertificate.p12 -out usercert.pem
openssl pkcs12 -legacy -nocerts -in myCertificate.p12 -out userkey.pem
```

| Option | Meaning |
|---|---|
| `-legacy` | Enables older algorithms (e.g. RC2) that OpenSSL 3 disables by default |
| `-clcerts` | Outputs only your certificate, not the CA chain |
| `-nokeys` | Omits the private key |
| `-nocerts` | Outputs only the private key |

**Passwords:**
- **Import password:** the one protecting the `.p12` file (asked by both commands).
- **PEM pass phrase:** a new one you choose for `userkey.pem`. You need it each time you create a proxy.

## 5. Set permissions

```bash
chmod 644 usercert.pem
chmod 600 userkey.pem
```

## 6. Keep the original file

```bash
mv -i myCertificate.p12 myCertificate-$$.p12
```

This keeps the `.p12` under a unique name, so a later certificate does not overwrite it.

## 7. Test

```bash
voms-proxy-init --voms cms --valid 192:00
voms-proxy-info --all
```

This requests a CMS proxy valid for up to 192 hours.

## Troubleshooting

| Problem | Fix |
|---|---|
| `unsupported` / `RC2-40-CBC` error | Make sure `-legacy` is included |
| `unknown option -legacy` | You have an older OpenSSL; remove `-legacy` |
| Key permission error | `chmod 600 ~/.globus/userkey.pem` |
| CMS VO error | Check that the new certificate is registered with your CMS VO membership |

The conversion steps target lxplus running RHEL / AlmaLinux 9.
