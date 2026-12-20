# DPI-SSL and Certificates

In the [hardening step](../03_Hardening_Firewall/README.md) I listed **DPI SSL** as a security service. This page shows what it actually takes to make it work: enabling it on a zone is not enough, because the firewall has to present its own certificate to the clients, and the clients have to trust it.

## How it works (short version)

With **DPI-SSL Client** on, the NSv sits in the middle of every HTTPS connection leaving the zone:

1. The client opens a TLS connection to a website, but the NSv answers with a certificate it generates on the fly, signed by the firewall's own CA.
2. The NSv decrypts and inspects the traffic with the security services (Gateway AV, Anti-Spyware, IPS, App Control), then opens a second TLS connection to the real website.
3. If the client does not trust the firewall's CA, the browser sees a certificate it cannot verify and shows an error.

So the certificate error is not a bug: it is the proof that interception is happening, and the fix is to install the firewall's CA certificate as a trusted root on the clients.

## Test setup

- **Zone:** `LAN` (Trusted), member interface `X0`, where the domain controller lives.
- **Test client:** the domain controller VM itself, using Chrome.

![Server Manager on the test VM](../docs/images/dpi-ssl/dc-server-manager.png)

*Server Manager on the test VM: computer `Fluffy-DC`, domain `Fluffy.local` (product ID redacted).*

## Step 1 — Baseline: DPI-SSL disabled on the zone

The LAN zone has Gateway AV, Anti-Spyware, IPS and App Control enabled, but the **DPI SSL Client** and **DPI SSL Server** columns are empty.

![LAN zone with DPI-SSL disabled](../docs/images/dpi-ssl/zone-dpi-ssl-disabled.png)

From the DC, browsing works normally (YouTube search):

![Browsing works before DPI-SSL](../docs/images/dpi-ssl/browser-before-dpi-ssl.png)

## Step 2 — Enable DPI-SSL on the zone

I enabled both **DPI SSL Client** and **DPI SSL Server** on the `LAN` zone.

![LAN zone with DPI-SSL enabled](../docs/images/dpi-ssl/zone-dpi-ssl-enabled.png)

DPI SSL Client is the one that matters in this test: it inspects HTTPS traffic leaving the zone. I enabled **DPI SSL Server** on purpose because I plan to use it later; it has no role here.

## Step 3 — Result without the certificate

Right after enabling it, HTTPS sites stopped loading on the DC. For example, `www.twitch.tv` fails with `NET::ERR_CERT_AUTHORITY_INVALID`. The site uses HSTS, so Chrome does not even offer a way to click through.

![Chrome certificate error with DPI-SSL on](../docs/images/dpi-ssl/browser-untrusted-certificate.png)

This is the expected behavior: the NSv presents a certificate signed by its own CA, and the DC does not trust that CA yet.

## Step 4 — Install the SonicWall DPI-SSL certificate

I took the **default DPI-SSL CA certificate** that ships with the NSv and installed it **manually** on the domain controller, in the *Trusted Root Certification Authorities* store.

In the other direction, I also installed a certificate created on the DC onto the NSv. It is not involved in this test: the certificate the browser receives is the NSv's default one, as step 5 shows.

## Step 5 — Result with the certificate installed

With the certificate trusted, HTTPS browsing works again with DPI-SSL enabled:

![Browsing works with DPI-SSL on and the certificate installed](../docs/images/dpi-ssl/browser-after-cert-installed.png)

To confirm who signs the certificates now, I opened the certificate of `twitch.tv` in Chrome. It is issued **by `SonicWALL Firewall DPI-SSL`** (organization `SonicWALL Inc.`), not by a public certificate authority:

![Chrome certificate viewer: twitch.tv issued by SonicWALL Firewall DPI-SSL](../docs/images/dpi-ssl/certificate-viewer-twitch.png)

## What this proves (and what it doesn't)

- **Proven:** DPI-SSL is active on the LAN zone. The certificate for `twitch.tv` is signed by the NSv instead of a public CA, the browser rejects it until the NSv's CA is trusted (step 3), and accepts it after installing the CA (step 5).
- **Not tested yet:** that the security services actually block something inside HTTPS, and any exclusions. For now I have not blocked anything, so this page only shows that decryption works without breaking browsing.

---

*Previous: [Windows Server 2025](../04_Windows_Server_2025/README.md)*
