+++
date = '2026-12-03'
draft = false
title = 'What the December 2 Cryptography Warnings Mean for Normal People'
description = 'Why yesterday’s NSA and AI warnings matter, how harvest-now-decrypt-later works, and how to think about your own passwords and cards.'
tags = ['cryptography', 'post-quantum', 'security', 'privacy', 'ai']
categories = ['Security', 'Engineering Practice']
toc = false
+++

Yesterday, the [National Security Agency][nsa-wiki] [ordered][nsa-advisory] operators of U.S. national security systems
to move to [post-quantum encryption][nist-whatis-pqc] immediately. Alongside it, the White House and the federal
cybersecurity agency [CISA][cisa-wiki] [disclosed][cisa-joint] that frontier AI labs had privately reported math
discoveries affecting “some cryptography currently in use,” while [OpenAI, Anthropic, Google, Apple, Microsoft, Amazon,
and Oracle][guardian-joint] joined [Cloudflare][cloudflare-safe] in publishing a [joint call][aljazeera-joint] the same
afternoon to adopt [post-quantum standards][fips-203] as soon as possible.

Security professionals have worried for years about “[Q-Day][qday-wiki]” (the day older public-key encryption stops
being safe), though everyone pictured a [physics lab unveiling a giant quantum computer][caltech-6100] rather than [AI
labs calling the White House][record-dec2]. Officially, the government says the new findings “do not present an
immediate and widespread threat.” Maybe that is true, or maybe no responsible government announces a live break on a
Wednesday afternoon while wire transfers still rely on the old math.

What makes yesterday hard to shrug off is how fast the goalposts have moved. In 2022, the [NSA’s original
schedule][cnsa-2] gave defense networks until 2030 to 2033 to finish switching. This June, a [White House executive
order][eo-14412] pulled federal deadlines forward to the end of 2030, and just five weeks ago on October 27, federal
standards agency [NIST’s final transition plan][nist-8547] still gave organizations until 2030 to start phasing out
older encryption and 2035 to retire it. Yesterday, the NSA changed its answer overnight to *now*, and [Bitcoin
plunged][btc-crash] as traders realized older crypto wallets sit exposed behind the same math. Agencies do not throw
out a ten-year schedule five weeks after printing it unless something real shifted, so if you want to assume December 2
was Q-Day (or close enough) and get ahead of the curve, you want to know what a regular person with a laptop, a phone,
and a bank account can do to protect themselves today.

Even if yesterday was *not* Q-Day yet, the practical danger for an ordinary person never required a spy agency or
criminal group to crack your encryption live while your browser tab was open. Internet traffic crosses dozens of
networks you do not own, and between [internet routing hijacks (BGP)][bgp-wiki] that briefly detour traffic through
foreign carriers, [undersea cable taps][cbs-sub], [rogue hotel][darkhotel-wired] or [airport Wi-Fi][airport-wifi], and
stolen cloud backups, encrypted packets get copied onto cheap hard drives every day. Security engineers call this
“[harvest now, decrypt later][hndl-wiki].” An eavesdropper records your scrambled web logins, private messages, or
remote work sessions today, pays pennies per gigabyte to store the traffic, and waits until faster hardware or better
math can unlock it and read everything you sent years earlier.

The replacement standards are called “post-quantum” cryptography because [Peter Shor][shor-wiki] [showed in
1994][shor-paper] that a large [quantum computer][qc-wiki] could break the two kinds of public-key math behind most
internet encryption ([RSA][rsa-wiki] and [elliptic curves][ecc-wiki]). Until recently, most of the industry treated that
as a physics problem for the 2030s, assuming current encryption was safe until someone built a big enough quantum
machine.
The catch is that nobody has [ever proven][aaronson-lec6] those problems are actually hard for *normal* computers to
solve either. People just tried for decades and came up short, which is why [late-November rumors][aaronson-wine] had
computer scientists quietly wondering whether an AI lab had put prime factoring into polynomial time on regular
hardware, or even proved [P = NP][pnp-wiki]. Those rumors did not come out of thin air: on November 20, mathematician
[Levent Alpöge][alpoge-wiki] and an internal Claude model at Anthropic produced a [machine-checked][aaronson-rh]
[proof][lean-rh] of the [Riemann Hypothesis][rh-wiki], one of the greatest questions in mathematics and the study of
prime numbers, which had gone unanswered for 167 years, followed ten days later by four more AI-assisted papers testing
[lattice][aaronson-told] [cryptography][cloudflare-safe]. Nobody outside the government briefings knows which algorithm
took a hit, though anyone who has watched [earlier][mgreen-riddle] [shifts][filippo-nsa] in NSA guidance can see the
problem: you do not have to wait around for quantum hardware if AI models start finding shortcuts in the math on regular
servers first.

## Key exchange, signatures, and why your disk is mostly fine

If you open the NSA’s PDF hoping for personal advice, you will find six pages written for someone running a military
[Certificate Authority][ca-wiki] and ordering defense [routers][router-wiki]. Making sense of it for your own life
starts with separating the two jobs public-key cryptography does whenever your laptop or phone connects to a server.

**[Key exchange][kex-wiki]** agrees on a temporary secret key to scramble the contents of your session, which is what
stops a traffic harvester from reading today’s tax returns, medical PDFs, source code, or passwords five years from now.
**[Digital signatures][sig-wiki]** (website certificates, [SSH][ssh-wiki] server login keys, and passkeys) only prove
who is on the other end *at the moment you connect*. Even if an attacker cracks your bank’s 2026 certificate signature
in 2031, they cannot travel back to 2026 to impersonate the bank during a connection that already closed. That is why
key exchange is an emergency today, whereas signatures only have to finish moving before someone can forge them live
(with one exception for hardware bootloaders and drive controller chips whose signature checks are baked into
unpatchable silicon at the factory).

That split also explains why browsers and messaging apps moved to [hybrid key exchanges][google-hybrid] like
X25519MLKEM768 rather than throwing older elliptic curves out overnight. A hybrid handshake runs traditional
[X25519][curve25519-wiki] curve math alongside NIST’s [module-lattice][filippo-kyber] standard (ML-KEM-768) and mixes
both secrets together, keeping what cryptographer [Daniel J. Bernstein][djb-wiki] calls the elliptic-curve
[seatbelt][djb-bugs] so an attacker must break [both][filippo-right] [kinds][djb-risk] of math to read a recorded
session.

Once a connection finishes that handshake, actual data encryption (both on the wire and on an encrypted laptop or phone
drive) switches to symmetric ciphers like [AES-256][aes-wiki] and [ChaCha20-Poly1305][chacha-wiki], which do not rely on
prime numbers or elliptic curves at all. Even a full-scale quantum computer cuts symmetric key strength [in
half][grover-paper] at best, leaving 256-bit local encryption [well above][cnsa-2] the NSA’s bar. For modern laptop and
phone encryption or [built-in SSD encryption][sed-deception] on modern NVMe drives, you probably should not worry right
now, beyond Windows 10 and Windows 11 PCs using standard software [BitLocker][ms-bitlocker-hw], which still defaults to
128-bit keys unless your PC uses Microsoft’s newer hardware-accelerated BitLocker.

## How to think about your own passwords, cards, and private data

The good news is that if you keep your devices reasonably up to date, much of this upgrade is already running quietly on
your behalf. Current desktop browsers, updated iPhones and Android phones, and chat apps like [Signal][signal-spqr] and
[iMessage][apple-pq3] already negotiate hybrid post-quantum encryption automatically, protecting [nearly three-quarters
of human web traffic][cloudflare-safe] reaching major networks like Cloudflare. Where ordinary people stay exposed is on
the long tail of standalone websites that have not upgraded their servers yet, on [WhatsApp][whatsapp-wiki] and
[RCS][rcs-wiki] (the modern replacement for SMS) that still use older, pre-quantum handshakes, and inside encrypted
files or password vaults (most famously [LastPass’s 2022 breach][lastpass-breach]) that attackers have already copied
onto their own drives.

Suppose you assume the worst: over the last couple of years, an internet routing detour, a compromised router, or hotel
Wi-Fi already recorded some of your logins and checkouts. Your first instinct might be to spend Saturday changing every
password you own. Do that blindly on a lagging shopping site or regional bank that still uses pre-quantum encryption,
though, and your password-change form travels inside the exact same breakable connection, handing a passive recorder
your brand-new password right alongside the old one.

A sensible personal response comes down to four habits ordered by what can and cannot be replaced later:

- **Protect secrets you can never rotate first.** You can replace a password or a Visa number in five minutes, and you
  can never rotate your Social Security number, medical records, tax returns, private family chats, or proprietary code.
  Keep your browser and phone OS current, and move sensitive conversations off WhatsApp or regular texting onto Signal
  or iMessage.
- **Check whether a site uses post-quantum encryption before rotating old passwords or developer keys.** When a site
  already protects its HTTPS web connections ([TLS][tls-wiki]) with post-quantum encryption, changing a password or
  access token you have reused since 2023 immediately turns every older recorded login packet into a dead secret. ([The
  browser section of the runbook][runbook-browsers] shows how to check any site in two clicks or install a toolbar
  indicator, and why Chrome still lacks a clean native warning.)
- **Put a [passkey][passkey-wiki] or [authenticator app][totp-wiki] (like [Google Authenticator][gauth-wiki] or
  [2FAS][2fas]) in front of lagging sites instead of churning passwords over old encryption.** Passkeys sign a
  single-use challenge rather than sending a password across the network, leaving a wiretap nothing reusable to decrypt
  later. Even on a site still running pre-quantum encryption, adding a passkey or app-based two-factor code means a
  decrypted 2025 password cannot get into your account on its own, and you can rotate the password cleanly once the
  server upgrades.
- **Prefer credit cards and tokenized wallets over raw debit cards.** Credit cards roll expiration dates and security
  codes every few years and cap fraud liability under the [Fair Credit Billing Act][fcba-wiki], unlike debit card
  numbers or bank routing details wired straight to your checking account. Using [Apple Pay][applepay-wiki], [Google
  Pay][gpay-wiki], or virtual credit card numbers keeps static card numbers out of recorded checkouts altogether.

Most lagging websites will catch up over the next couple of years without regular people needing to edit configuration
files. If you want to verify and tighten your own setup today, [the companion runbook][companion-runbook] starts with
quick checks for everyday browsers, phones, password managers, and disk encryption, with a table of contents so you can
stop there or jump ahead to macOS, post-quantum SSH, and Linux.

---

*I wrote this post with [Gemini 4 Carbon][gemini], using the model like a reporter for source research and rough
drafts while acting as a hands-on editor over the argument, structure, cuts, and voice. More on [how I
write](/how-i-write/).*

[nsa-wiki]: https://en.wikipedia.org/wiki/National_Security_Agency
[nsa-advisory]: https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html
[nist-whatis-pqc]: https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography
[cisa-wiki]: https://en.wikipedia.org/wiki/Cybersecurity_and_Infrastructure_Security_Agency
[cisa-joint]: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
[guardian-joint]: https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption
[cloudflare-safe]: https://blog.cloudflare.com/pq-is-still-safe/
[aljazeera-joint]: https://www.aljazeera.com/economy/2026/12/3/tech-giants-urge-shift-to-post-quantum-encryption-after-us-govt-warning
[fips-203]: https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf
[qday-wiki]: https://en.wikipedia.org/wiki/Quantum_threat
[caltech-6100]: https://www.caltech.edu/about/news/caltech-team-sets-record-with-6100-qubit-array
[record-dec2]: https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance
[cnsa-2]: https://en.wikipedia.org/wiki/Commercial_National_Security_Algorithm_Suite
[eo-14412]: https://www.federalregister.gov/documents/2026/06/25/2026-12909/securing-the-nation-against-advanced-cryptographic-attacks
[nist-8547]: https://csrc.nist.gov/pubs/ir/8547/final
[btc-crash]: https://bitcoinmagazine.com/markets/bitcoin-price-crashes-quantum-fears
[bgp-wiki]: https://en.wikipedia.org/wiki/BGP_hijacking
[cbs-sub]: https://www.cbsnews.com/news/new-sub-can-tap-undersea-cables/
[darkhotel-wired]: https://www.wired.com/2014/11/darkhotel-malware/
[airport-wifi]: https://www.securityweek.com/australian-man-sentenced-to-prison-for-wi-fi-attacks-at-airports-and-on-flights/
[hndl-wiki]: https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later
[shor-wiki]: https://en.wikipedia.org/wiki/Peter_Shor
[shor-paper]: https://arxiv.org/abs/quant-ph/9508027
[qc-wiki]: https://en.wikipedia.org/wiki/Quantum_computing
[rsa-wiki]: https://en.wikipedia.org/wiki/RSA_(cryptosystem)
[ecc-wiki]: https://en.wikipedia.org/wiki/Elliptic-curve_cryptography
[aaronson-lec6]: https://www.scottaaronson.com/democritus/lec6.html
[aaronson-wine]: https://scottaaronson.blog/?p=10362
[pnp-wiki]: https://en.wikipedia.org/wiki/P_versus_NP_problem
[alpoge-wiki]: https://en.wikipedia.org/wiki/Levent_Alp%C3%B6ge
[aaronson-rh]: https://scottaaronson.blog/?p=10344
[lean-rh]: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
[rh-wiki]: https://en.wikipedia.org/wiki/Riemann_hypothesis
[aaronson-told]: https://scottaaronson.blog/?p=10405
[mgreen-riddle]: https://blog.cryptographyengineering.com/2015/10/22/a-riddle-wrapped-in-a-curve/
[filippo-nsa]: https://words.filippo.io/nsa-advisory/
[ca-wiki]: https://en.wikipedia.org/wiki/Certificate_authority
[router-wiki]: https://en.wikipedia.org/wiki/Router_(computing)
[kex-wiki]: https://en.wikipedia.org/wiki/Key_exchange
[sig-wiki]: https://en.wikipedia.org/wiki/Digital_signature
[ssh-wiki]: https://en.wikipedia.org/wiki/Secure_Shell
[google-hybrid]: https://security.googleblog.com/2023/08/protecting-chrome-traffic-with-hybrid.html
[curve25519-wiki]: https://en.wikipedia.org/wiki/Curve25519
[filippo-kyber]: https://words.filippo.io/kyber-math/
[djb-wiki]: https://en.wikipedia.org/wiki/Daniel_J._Bernstein
[djb-bugs]: https://blog.cr.yp.to/20260704-bugs.html
[filippo-right]: https://words.filippo.io/right-answers/
[djb-risk]: https://blog.cr.yp.to/20260630-risk.html
[aes-wiki]: https://en.wikipedia.org/wiki/Advanced_Encryption_Standard
[chacha-wiki]: https://en.wikipedia.org/wiki/ChaCha20-Poly1305
[grover-paper]: https://arxiv.org/abs/quant-ph/9605043
[sed-deception]: https://en.wikipedia.org/wiki/Hardware-based_full_disk_encryption
[ms-bitlocker-hw]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/
[signal-spqr]: https://signal.org/blog/spqr/
[apple-pq3]: https://security.apple.com/blog/imessage-pq3/
[whatsapp-wiki]: https://en.wikipedia.org/wiki/WhatsApp
[rcs-wiki]: https://en.wikipedia.org/wiki/Rich_Communication_Services
[lastpass-breach]: https://en.wikipedia.org/wiki/2022_LastPass_data_breach
[tls-wiki]: https://en.wikipedia.org/wiki/Transport_Layer_Security
[runbook-browsers]: /posts/hardening-macos-linux-and-ssh-for-post-quantum-crypto/#web-browsers-chrome-safari-and-firefox
[passkey-wiki]: https://en.wikipedia.org/wiki/Passkey
[totp-wiki]: https://en.wikipedia.org/wiki/Time-based_one-time_password
[gauth-wiki]: https://en.wikipedia.org/wiki/Google_Authenticator
[2fas]: https://2fas.com/
[fcba-wiki]: https://en.wikipedia.org/wiki/Fair_Credit_Billing_Act
[applepay-wiki]: https://en.wikipedia.org/wiki/Apple_Pay
[gpay-wiki]: https://en.wikipedia.org/wiki/Google_Pay_(payment_method)
[companion-runbook]: /posts/hardening-macos-linux-and-ssh-for-post-quantum-crypto/
[gemini]: https://deepmind.google/models/model-cards/gemini-4-carbon/
