+++
date = '2026-12-03'
draft = false
title = 'The Post-Quantum Security Runbook, from Browsers and Passwords to SSH and Linux'
description = 'What I found checking my own browsers, phones, VPNs, password managers, disk encryption, macOS, SSH, and Linux.'
tags = ['cryptography', 'post-quantum', 'security', 'ssh', 'linux', 'macos']
categories = ['Security', 'Engineering Practice']
toc = true
+++

After yesterday’s cryptography warnings (covered in [the companion essay][companion-essay]), I compiled this list to see
what *I* can actually do to protect my own devices and accounts today. If you want to assume December 2 really was a
quiet “[Q-Day][qday-wiki]” (or close enough) and get ahead of the curve rather than waiting for vendors to retire every
older fallback, here is what works right now.

The first five sections cover quick checks for everyday browsers, phones, messaging apps, common VPNs, password
managers, and disk encryption. Use the table of contents to stop there, or keep going through the last three sections if
you want macOS, remote server logins over [SSH][ssh-wiki], and Linux to follow yesterday’s [NSA advisory][nsa-advisory]
and block older, pre-quantum encryption instead of quietly falling back to it.

## Web browsers (Chrome, Safari, and Firefox)

[Chrome 131][chrome-mlkem] (November 2024, along with Edge and Brave), [Firefox 132][firefox-132] (October 2024), and
[Safari 26][apple-tls] (September 2025) all turn on hybrid post-quantum encryption (X25519MLKEM768) by default for
standard HTTPS web connections ([TLS][tls-wiki] 1.3).

- **Confirm your browser is using post-quantum encryption in five seconds:** Open [Cloudflare’s trace page][cf-trace]
  and check for `kex=X25519MLKEM768`.
- **Check a specific website before typing sensitive data or changing a password:** Open your browser’s developer tools
  (press `F12` or `Option-Command-I`, then open the `Security` panel in Chrome, Edge, or Brave, or `Network` then click
  the main request and open `Security` in Firefox) and look for `X25519MLKEM768` under key exchange. Website
  *certificates* still show older [RSA][rsa-wiki] or [elliptic-curve][ecc-wiki] signatures while compact [Merkle Tree
  Certificates][cf-mtc] roll out across 2027, which does not expose recorded sessions.
- **Install a toolbar indicator to spot pre-quantum websites:** Neither Chrome nor Firefox displays a built-in
  address-bar warning (or `chrome://flags` toggle) when a site falls back to pre-quantum encryption. Firefox exposes
  read-only handshake details to extensions natively, so Cloudflare engineer Bas Westerbaan’s open-source
  **[PQSpy][pqspy-amo]** add-on ([source][pqspy-gh]) passively badges every tab on desktop Firefox and Firefox for
  Android. Chrome hides TLS handshakes from normal extensions, so Chrome Web Store tools like **[Are We Post-Quantum
  Yet?][awpqy-cws]** only work on demand and require broad browser `debugger` permissions to inspect a tab.
- **Block silent downgrades to older TLS 1.2 in Firefox:** Neither Chrome nor Firefox offers a toggle to block older
  X25519 key exchanges inside TLS 1.3 without breaking roughly 70 percent of standalone websites. What you *can* do in
  Firefox is open `about:config`, set `security.tls.version.min` to `4` (blocking older TLS 1.2 servers, which can never
  negotiate post-quantum encryption), and keep a separate “legacy” browser profile for broken old portals.

## Phones and messaging apps

- **iPhone and iPad:** Any [iPhone 11][iphone11-wiki] (shipped September 2019) or [second-generation iPhone
  SE][iphonese-wiki] (April 2020) or newer can update to [iOS 26 or 27][apple-tls] (`Settings`, `General`, `Software
  Update`) for system-wide post-quantum encryption across Safari and apps. Older phones like the 2018 iPhone XR and XS
  cap out at iOS 18, which leaves [iMessage][apple-pq3] protected while Safari and other apps stay on pre-quantum HTTPS.
- **Android:** On Android 15 (October 2024) or newer, open `Settings`, `Security & privacy`, `System & updates`, and
  verify **Google Play system updates** are current so Chrome and apps receive [post-quantum HTTPS][android-conscrypt]
  without waiting on carrier OS updates (and [Android 17][android-17] protects device startup checks too).
- **Messaging apps:** Move sensitive conversations off [WhatsApp][whatsapp-wiki] and [RCS][rcs-wiki] (the modern
  replacement for SMS), which both still rely on older [Curve25519][curve25519-wiki] encryption, onto
  [Signal][signal-spqr] or [iMessage][apple-pq3].

## Common VPN apps

- **[ExpressVPN][expressvpn-wiki] and [Surfshark][surfshark-wiki]:** Update the app and keep the default protocol
  (**Lightway** in ExpressVPN, **WireGuard** in Surfshark), both of which negotiate post-quantum encryption
  automatically across desktop and mobile.
- **[NordVPN][nordvpn-wiki]:** Open app settings, select the **NordLynx** protocol, and toggle **Post-quantum
  encryption** on manually (available on desktop and mobile, though still off by default on many installs).
- **[Mullvad][mullvad-pq]:** Post-quantum WireGuard tunnels are enabled by default on desktop. On iPhone and Android,
  open `VPN settings` and confirm `Quantum-resistant tunnel` is turned on.
- **[Cloudflare WARP (1.1.1.1)][warp-pq]:** Update the client and keep its default **MASQUE** tunnel setting enabled for
  automatic post-quantum encryption.
- **[Proton VPN][protonvpn-wiki] and corporate VPNs:** Proton VPN has not finished rolling out post-quantum tunnels
  across its apps yet, and most corporate work VPNs (like Cisco Secure Client or Palo Alto GlobalProtect) still use
  pre-quantum handshakes unless your IT team upgraded them recently. For work or home networks,
  **[Tailscale][tailscale-pq]** (`1.106.3+`, December 2, 2026) negotiates post-quantum WireGuard automatically, and
  **[OpenVPN][openvpn-gh]** `2.7+` supports it when built against OpenSSL `3.5+` (`tls-groups X25519MLKEM768`).

## Passkeys, password managers, and rotating passwords

- **Passkeys and security keys:** [Passkeys][passkey-wiki] and [YubiKey][yubico-pqc] USB security keys sign a fresh,
  single-use challenge rather than sending a secret over the wire, leaving a traffic recorder nothing reusable to
  decrypt later. Post-quantum software passkeys ([ML-DSA][fips-204]) arrived in [1Password 8.12.44][1p-passkeys]
  (October 2026), while non-upgradable hardware YubiKey 5 tokens stay safe to use today and only need replacing later
  before live signature forgery becomes practical. “Sign in with Google” and “Sign in with Apple” buttons ([OAuth
  2.0][rfc-9700]) issue short-lived login tokens that expire in minutes or hours, so only long-lived “keep me signed in”
  refresh tokens or static developer keys sent over pre-quantum encryption stay exposed.
- **Password managers:** A local [KeePassXC][keepass-kdbx] file or a solo [Bitwarden][bitwarden-enc] vault set to
  [Argon2id][argon2-wiki] password hashing and [AES-256][aes-wiki] uses zero public-key cryptography at rest.
  [1Password][1p-design] enabled X25519MLKEM768 HTTPS on the web in March 2026 and across [all native apps][1p-tls] in
  September 2026, closing the network wiretap window, while its internal multi-device and shared-vault keys (like
  Bitwarden Organization collections) still wrap symmetric vault keys in RSA-2048 if a provider’s server database were
  ever stolen. Anyone still keeping credentials in LastPass after its [2022 vault breach][lastpass-breach] should
  migrate off and rotate every password in that vault immediately.
- **Safe rotation checklist:** Check developer tools `Security` (or PQSpy in Firefox) on each important account before
  rotating anything. When the site uses `X25519MLKEM768` (or `mlkem768x25519-sha256` over SSH), rotate passwords and
  developer API keys that have sat unchanged since 2023. When a lagging site still uses pre-quantum X25519 or TLS 1.2,
  enroll a passkey or [authenticator app][totp-wiki] (like [Google Authenticator][gauth-wiki] or [2FAS][2fas]) instead
  of sending a new password across an older connection.

## Full-disk encryption (Windows, macOS, Linux, and NVMe)

Because 256-bit symmetric encryption already clears the [NSA’s 256-bit standard][cnsa-2], you probably should not worry
right now about [Apple FileVault][apple-filevault] on Apple Silicon, [iOS Data Protection][apple-dp], default 512-bit
[Linux disk encryption (LUKS2)][cryptsetup-faq], or [built-in SSD encryption][sed-deception] on modern NVMe drives
(those links spell out the drive-firmware caveats if you want the weeds). Only two setups need checking:

- **Windows 10 and Windows 11 BitLocker:** Standard software BitLocker across Windows 10 (since version 1511 in 2015)
  and Windows 11 still defaults to 128-bit AES (`XTS-AES 128`), unless your PC is a newer 2026 laptop using Microsoft’s
  [Hardware-Accelerated BitLocker][ms-bitlocker-hw] (which defaults to 256-bit). Run `manage-bde -status C:` in an
  elevated Command Prompt or PowerShell window. If it reports `XTS-AES 128`, you can set [Microsoft’s 256-bit policy
  default][ms-bitlocker-cfg] from the command line (which also works on Windows Home, where `gpedit.msc` is missing),
  decrypt the drive, and turn 256-bit BitLocker back on once decryption finishes:

```cmd
reg add HKLM\SOFTWARE\Policies\Microsoft\FVE /v EncryptionMethodWithXtsOs /t REG_DWORD /d 7 /f
manage-bde -off C:
:: Wait until manage-bde -status C: shows 0.0% encrypted, then re-enable with 256-bit XTS-AES:
manage-bde -on C: -em XTS_AES256 -rp
```

- **Older Linux LUKS volumes:** Run `sudo cryptsetup luksDump /dev/nvme0n1p3` and confirm `MK bits: 512` (XTS disk mode
  splits a 256-bit key in half down to 128-bit AES). If an older Linux install shows `256`, take a full backup and
  upgrade in place with [`sudo cryptsetup reencrypt --new-key-size 512`][cryptsetup-reencrypt].

## macOS 27 terminal tools, Homebrew curl, and OpenSSH 10.6

Apple’s command-line tools on macOS 27 (*Golden Gate*, September 2026) lag behind Safari. Stock macOS 27.0.1 ships
[OpenSSH 10.3p1][ssh-10-3] (April 2026, which protects session key exchange with `mlkem768x25519-sha256` while lacking
post-quantum login keys), and updating to **macOS 27.2.1** (November 9, 2026) for [OS security fixes][apple-sec] only
reaches **[OpenSSH 10.5p1][ssh-10-5]** (August 2026). Worse, OpenSSH 10.4 and 10.5 used a temporary `@openssh.com` key
format that **[OpenSSH 10.6][ssh-10-6]** (October 6, 2026) dropped without backwards compatibility, breaking every
post-quantum key created on 10.4 or 10.5.

- **Install Homebrew OpenSSH 10.6p2 (November 5, 2026) and verify `PATH` order:** Ensure `/opt/homebrew/bin` precedes
  `/usr/bin` so `ssh` and `ssh-keygen` run Homebrew’s OpenSSL 4.0 build instead of `/usr/bin/ssh`.

```bash
brew install openssh
/opt/homebrew/bin/ssh -V
```

- **Generate a [composite][ietf-composite] `mldsa44-ed25519` keypair alongside `id_ed25519`:** Keep `~/.ssh/id_ed25519`
  in place, since both ends need OpenSSH 10.6+ to use `ssh-mldsa44-ed25519` and neither `github.com` nor `gitlab.com`
  accepts post-quantum user keys for `git push` yet:

```bash
/opt/homebrew/bin/ssh-keygen -t mldsa44-ed25519 -C "you@example.com"
```

- **Add `IgnoreUnknown` and pick how passphrases unlock:** Add `IgnoreUnknown UseKeychain,WarnWeakCrypto` at the top of
  `~/.ssh/config` (already included in the config block in the next section) so Homebrew’s `ssh` ignores Apple-only
  config options without exiting on an error. For passphrase caching on your new post-quantum key, macOS’s built-in
  background `ssh-agent` is too old to hold `mldsa44` keys, leaving two clean options:
  - **Recommended for most people:** Do nothing extra. Your existing `id_ed25519` key keeps unlocking silently from
    macOS Keychain, and `ssh` only asks for a passphrase on the rare OpenSSH 10.6 server that accepts your new key.
  - **If you log into OpenSSH 10.6 servers constantly:** Add `eval "$(/opt/homebrew/bin/ssh-agent -s)" >/dev/null` to
    `~/.zshrc` and run `/opt/homebrew/bin/ssh-add ~/.ssh/id_mldsa44_ed25519` to cache the unlocked key in memory.
- **Use Homebrew `curl` (or `nscurl`) instead of `/usr/bin/curl` when testing HTTPS:** Stock `/usr/bin/curl` and
  `/usr/bin/openssl` on macOS 27 link against LibreSSL 3.3.6, which lacks X25519MLKEM768 and makes post-quantum servers
  look pre-quantum. Installing `curl` via Homebrew (`brew install curl`, linked against OpenSSL 4.0) fixes that and lets
  you pass `--curves X25519MLKEM768` to refuse pre-quantum connections outright. Just note that Homebrew installs `curl`
  **keg-only** so it does not shadow `/usr/bin/curl`, meaning you must prepend `/opt/homebrew/opt/curl/bin` to `PATH` or
  call `/opt/homebrew/opt/curl/bin/curl` directly (or use Apple’s built-in `nscurl` with zero installs):

```bash
# Homebrew curl (keg-only: invoke directly or add /opt/homebrew/opt/curl/bin to PATH)
brew install curl
/opt/homebrew/opt/curl/bin/curl -vso /dev/null https://pq.cloudflareresearch.com 2>&1 | grep 'SSL connection using'

# Zero-install macOS 26 and 27 alternative
nscurl --tls-diagnostics https://pq.cloudflareresearch.com 2>&1 | grep 'Negotiated TLS'

# Linux or Homebrew OpenSSL 3.5+ / 4.0+ (Peer Temp Key is omitted on ML-KEM handshakes)
openssl s_client -connect pq.cloudflareresearch.com:443 -servername pq.cloudflareresearch.com -tls1_3 -brief </dev/null 2>&1 \
  | grep -E 'Protocol version|Ciphersuite|Negotiated TLS1\.3 group'
```

## Auditing GitHub, jump hosts, and blocking SSH fallbacks

Public `github.com` and non-U.S. Enterprise Cloud tenants (`*.ghe.com`) rolled out post-quantum SSH in [September
2025][gh-pq-2025] and enabled `mlkem768x25519-sha256` on [September 22, 2026][gh-pq-2026]. Two corporate GitHub setups
still lag in late 2026: **self-hosted GitHub Enterprise Server** appliances prior to **GHES 3.24**, and **U.S. FIPS
data-residency endpoints (`us.ghe.com`)** waiting on federal validation for [FIPS 203][fips-203].

- **Audit GitHub or any jump host in one second:** `PreferredAuthentications=none` checks key exchange without needing
  an account or two-factor prompt, and omitting `head -1` ensures two-hop `ProxyJump` (`-J`) checks show *both*
  handshakes (avoid passing `-o KexAlgorithms=...` on a `-J` command line, since OpenSSH applies `-o` only to the final
  host):

```bash
ssh -v -T git@github.com 2>&1 \
  | grep -E 'Connecting to|kex: algorithm|host key algorithm|WARNING.*post-quantum'

ssh -v -o BatchMode=yes -o PreferredAuthentications=none bastion.corp.example.com 2>&1 \
  | grep -E 'Connecting to|kex: algorithm|WARNING.*post-quantum'
```

- **Refuse pre-quantum SSH by default in `~/.ssh/config` (with explicit exceptions):** Put known pre-quantum stragglers
  at the top with [OpenSSH 10.1’s][ssh-10-1] `WarnWeakCrypto yes` warning banner active, and lock `Host *` at the bottom
  strictly to post-quantum key exchanges and 256-bit ciphers so unupgraded servers fail visibly instead of downgrading:

```ssh-config
IgnoreUnknown UseKeychain,WarnWeakCrypto

# Explicit pre-quantum exceptions: treat sessions as harvestable, avoid sending long-lived secrets
Host ghes.corp.example.com us.ghe.com old-router.local
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,curve25519-sha256,ecdh-sha2-nistp384
    WarnWeakCrypto yes

# Default-deny pre-quantum key exchange and 128-bit symmetric ciphers everywhere else
Host *
    IdentityFile ~/.ssh/id_mldsa44_ed25519
    IdentityFile ~/.ssh/id_ed25519
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com
    Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com,aes256-ctr
    MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
    AddKeysToAgent yes
    UseKeychain yes
```

## Linux servers, workstations, and repository secrets

Check your Linux distribution’s crypto versions before editing `/etc`, since feeding unknown algorithm names to an older
service stops it from starting. **Debian 13** (August 2025), **Ubuntu 26.04 LTS** (April 2026), **Fedora 43 and 44**
(October 2025 and April 2026), and **RHEL 10.1 and 10.2** (plus **RHEL 9.7 and 9.8** via `DEFAULT:PQ`) ship OpenSSH 9.9+
with [OpenSSL 3.5 LTS][openssl-35] (April 2025), while **Fedora 45** (November 2026) and **Arch Linux** ship OpenSSH
10.6 and [OpenSSL 4.0][openssl-40] (April 2026). **Ubuntu 24.04 LTS** (April 2024) is the common trap, pinned to OpenSSH
9.6p1 (`sntrup761x25519-sha512@openssh.com` only) and OpenSSL 3.0.13 (no native ML-KEM).

- **Harden `sshd` and client `ssh` via a `10-` drop-in:** OpenSSH reads `*.conf` drop-ins first-match-wins in
  alphabetical order, so `10-pq-hardening.conf` runs ahead of `50-redhat.conf` and `50-cloud-init.conf`. Wildcard
  negation strips pre-quantum key exchanges cleanly across OpenSSH 9.0 through 10.6 without breaking Ubuntu 24.04 on
  missing `mlkem` names:

```ssh-config
# /etc/ssh/sshd_config.d/10-pq-hardening.conf (and /etc/ssh/ssh_config.d/10-pq-hardening.conf)
KexAlgorithms -diffie-hellman-*,ecdh-*,curve25519-*
Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com,aes256-ctr
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
```

  On OpenSSH 10.6+ servers, run `sudo ssh-keygen -A` to generate `/etc/ssh/ssh_host_mldsa44_ed25519_key`, keep
  `ssh-ed25519` listed alongside it if `HostKey` lines are explicit, and test with `sudo sshd -t` before reloading.

- **Disable pre-quantum TLS groups on Fedora and RHEL via [`crypto-policies`][crypto-policies]:** Save
  `/etc/crypto-policies/policies/modules/PQ-ONLY.pmod` using exact curve names rather than `-SECP*` (which would strip
  hybrid `SECP256R1-MLKEM768` too), enable with `sudo update-crypto-policies --set DEFAULT:PQ-ONLY`
  (`DEFAULT:PQ:PQ-ONLY` on RHEL 9.7 and 9.8), and revert with `--set DEFAULT` if needed:

```ini
protocol = -TLS1.2 -DTLS1.2
group = -X25519 -X448 -SECP256R1 -SECP384R1 -SECP521R1 -FFDHE-2048 -FFDHE-3072 -FFDHE-4096 -FFDHE-6144 -FFDHE-8192
key_exchange = -DHE -RSA -DHE-RSA -PSK -DHE-PSK -ECDHE-PSK -RSA-PSK -DHE-GSS -ECDHE-GSS
cipher = -AES-128-GCM -AES-128-CCM -AES-128-CTR -AES-128-CBC -CAMELLIA-128-GCM -CAMELLIA-128-CBC
```

- **Disable pre-quantum TLS groups on Debian 13, Ubuntu 26.04, and Arch via [`openssl.cnf`][openssl-conf]:** On OpenSSL
  3.5+ or 4.0 systems (**never** on Ubuntu 24.04’s OpenSSL 3.0), preserve `providers = provider_sect` inside
  `[openssl_init]` in `/etc/ssl/openssl.cnf` and restrict `[system_default_sect]` (prefix one-off calls to legacy
  mirrors with `OPENSSL_CONF=/dev/null`, and note that Go and `rustls` binaries ignore `openssl.cnf`):

```ini
[system_default_sect]
MinProtocol = TLSv1.3
Groups = X25519MLKEM768:SecP256r1MLKEM768:SecP384r1MLKEM1024:MLKEM768:MLKEM1024
Ciphersuites = TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
```

- **Lock down standalone WireGuard and Git or cloud secret files:** Plain kernel [WireGuard][wg-paper] uses pre-quantum
  Curve25519 unless you add a 256-bit `PresharedKey` (`umask 077 && wg genpsk`) under `[Peer]` or rotate post-quantum
  pre-shared keys with [Rosenpass][rosenpass]. Encrypted secret files committed to Git or backed up to S3 (`git-crypt`,
  PGP, or older `age` keys) stay exposed forever to anyone who clones the repo, so upgrade to [`age`
  1.3.0+][filippo-age] (December 28, 2025, supported in SOPS 3.12+) to re-encrypt secrets to hybrid `mlkem768x25519`
  recipients (`age1pq1...`), alongside symmetric backup tools like Restic and Borg:

```bash
age-inspect secrets.env.age
age-keygen -pq -o ~/.config/age/pq-key.txt
```

---

*I wrote this post with [Gemini 4 Carbon][gemini], using the model like a reporter for source research and rough
drafts while acting as a hands-on editor over the argument, structure, cuts, and voice. More on [how I
write](/how-i-write/).*

[companion-essay]: /posts/what-the-december-2-crypto-warnings-mean-for-normal-people/
[qday-wiki]: https://en.wikipedia.org/wiki/Quantum_threat
[ssh-wiki]: https://en.wikipedia.org/wiki/Secure_Shell
[nsa-advisory]: https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html
[chrome-mlkem]: https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html
[firefox-132]: https://www.mozilla.org/en-US/firefox/132.0/releasenotes/
[apple-tls]: https://support.apple.com/en-us/122756
[tls-wiki]: https://en.wikipedia.org/wiki/Transport_Layer_Security
[cf-trace]: https://cloudflare.com/cdn-cgi/trace
[rsa-wiki]: https://en.wikipedia.org/wiki/RSA_(cryptosystem)
[ecc-wiki]: https://en.wikipedia.org/wiki/Elliptic-curve_cryptography
[cf-mtc]: https://blog.cloudflare.com/pq-ca-with-mtcs/
[pqspy-amo]: https://addons.mozilla.org/en-US/firefox/addon/pqspy/
[pqspy-gh]: https://github.com/bwesterb/pqspy
[awpqy-cws]: https://chromewebstore.google.com/detail/are-we-post-quantum-yet/hnhckbonhdphablpjmbfhpkbkfjdeecb
[iphone11-wiki]: https://en.wikipedia.org/wiki/IPhone_11
[iphonese-wiki]: https://en.wikipedia.org/wiki/IPhone_SE_(2nd_generation)
[apple-pq3]: https://security.apple.com/blog/imessage-pq3/
[android-conscrypt]: https://source.android.com/docs/core/ota/modular-system/conscrypt
[android-17]: https://security.googleblog.com/2026/03/security-for-quantum-era-implementing.html
[whatsapp-wiki]: https://en.wikipedia.org/wiki/WhatsApp
[rcs-wiki]: https://en.wikipedia.org/wiki/Rich_Communication_Services
[curve25519-wiki]: https://en.wikipedia.org/wiki/Curve25519
[signal-spqr]: https://signal.org/blog/spqr/
[expressvpn-wiki]: https://en.wikipedia.org/wiki/ExpressVPN
[surfshark-wiki]: https://en.wikipedia.org/wiki/Surfshark_VPN
[nordvpn-wiki]: https://en.wikipedia.org/wiki/NordVPN
[mullvad-pq]: https://mullvad.net/en/blog/quantum-resistant-tunnels-are-now-the-default-on-desktop
[warp-pq]: https://blog.cloudflare.com/post-quantum-warp/
[protonvpn-wiki]: https://en.wikipedia.org/wiki/Proton_VPN
[tailscale-pq]: https://github.com/tailscale/tailscale/releases/tag/v1.106.3
[openvpn-gh]: https://github.com/OpenVPN/openvpn
[passkey-wiki]: https://en.wikipedia.org/wiki/Passkey
[yubico-pqc]: https://www.yubico.com/blog/future-proofing-authentication-a-look-at-the-future-of-post-quantum-cryptography/
[fips-204]: https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf
[1p-passkeys]: https://1password.com/blog/post-quantum-passkeys/
[rfc-9700]: https://www.rfc-editor.org/rfc/rfc9700
[keepass-kdbx]: https://keepass.info/help/kb/kdbx.html
[bitwarden-enc]: https://bitwarden.com/help/what-encryption-is-used/
[argon2-wiki]: https://en.wikipedia.org/wiki/Argon2
[aes-wiki]: https://en.wikipedia.org/wiki/Advanced_Encryption_Standard
[1p-design]: https://agilebits.github.io/security-design/
[1p-tls]: https://1password.com/blog/post-quantum-cryptography
[lastpass-breach]: https://en.wikipedia.org/wiki/2022_LastPass_data_breach
[totp-wiki]: https://en.wikipedia.org/wiki/Time-based_one-time_password
[gauth-wiki]: https://en.wikipedia.org/wiki/Google_Authenticator
[2fas]: https://2fas.com/
[cnsa-2]: https://en.wikipedia.org/wiki/Commercial_National_Security_Algorithm_Suite
[apple-filevault]: https://support.apple.com/guide/security/volume-encryption-with-filevault-in-macos-sec59b0b31ff/web
[apple-dp]: https://support.apple.com/guide/security/data-protection-overview-sec419bb2871/web
[cryptsetup-faq]: https://gitlab.com/cryptsetup/cryptsetup/-/wikis/FrequentlyAskedQuestions
[sed-deception]: https://en.wikipedia.org/wiki/Hardware-based_full_disk_encryption
[ms-bitlocker-hw]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/
[ms-bitlocker-cfg]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/configure
[cryptsetup-reencrypt]: https://man7.org/linux/man-pages/man8/cryptsetup-reencrypt.8.html
[ssh-10-3]: https://github.com/openssh/openssh-portable/releases/tag/V_10_3_P1
[apple-sec]: https://support.apple.com/en-us/100100
[ssh-10-5]: https://github.com/openssh/openssh-portable/releases/tag/V_10_5_P1
[ssh-10-6]: https://github.com/openssh/openssh-portable/releases/tag/V_10_6_P1
[ietf-composite]: https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/
[gh-pq-2025]: https://github.blog/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/
[gh-pq-2026]: https://github.blog/changelog/2026-09-22-security-improvements-for-ssh/
[fips-203]: https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf
[ssh-10-1]: https://github.com/openssh/openssh-portable/releases/tag/V_10_1_P1
[openssl-35]: https://openssl-library.org/post/2025-04-08-openssl-35-final-release/
[openssl-40]: https://openssl-library.org/post/2026-04-14-openssl-40-final-release/
[crypto-policies]: https://www.mankier.com/7/crypto-policies
[openssl-conf]: https://docs.openssl.org/3.5/man3/SSL_CONF_cmd/
[wg-paper]: https://www.wireguard.com/papers/wireguard.pdf
[rosenpass]: https://rosenpass.eu/
[filippo-age]: https://words.filippo.io/post-quantum-age/
[gemini]: https://deepmind.google/models/model-cards/gemini-4-carbon/
