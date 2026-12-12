<a href="https://handshakelab.cc"><img src="assets/header.svg" width="100%" alt="Handshake Lab. Independent security research."></a>

**Handshake Lab: I look for the places where secure connections quietly stop being secure.**

<p>
  <a href="https://handshakelab.cc"><code>./site</code></a>&nbsp;
  <a href="https://handshakelab.cc/research/"><code>./research</code></a>&nbsp;
  <a href="mailto:hello@handshakelab.cc"><code>./contact</code></a>&nbsp;
  <a href="https://buymeacoffee.com/handshakelab"><code>./support</code></a>
</p>

### What I work on

- **Silent TLS and post-quantum downgrade paths in open-source mail servers.** Cases where a server or client quietly falls back to weaker key exchange or to cleartext without telling anyone.
- **Local trust boundaries in desktop and VPN clients.** What one user or process on a machine can make another user's app do.
- **Access-control and information-leak bugs in open-source web software.**

### How I work

- **Lab-only.** Every finding is reproduced on software I build and run locally. No testing against other people's or production systems.
- **Coordinated disclosure.** Reports go to the maintainer or the vendor's programme first. Write-ups are published only after a fix ships.
- **Claims match evidence.** A report says only what was reproduced, with logs and scripts attached, and states its own limits.
- **AI-assisted, and disclosed as such.** Analysis is done with AI help and every report says so.
- **No weaponised exploits.** Proofs of concept are inert and show the effect, nothing more.

### Published advisories

| Advisory | Project | Severity | Summary | Fixed in |
|:--|:--|:--|:--|:--|
| [`GHSA-9v5r-h9fv-hh4j`](https://github.com/haraka/Haraka/security/advisories/GHSA-9v5r-h9fv-hh4j) | Haraka (npm) | Low | Outbound "TLS NO-GO" record was set by errors that are not STARTTLS failures, so one transient network fault could cause up to 7 days of cleartext delivery to a host whose TLS works (only with `disable_for_failed_hosts` enabled). Affected 2.8.20 to 3.5.4. | 3.5.5 |

Credited as reporter on the advisory. A CVE was requested by the maintainers and is pending.

### In progress

Several more reports are under coordinated disclosure with vendors. Details follow after fixes ship.

### Software studied

Mail servers audited for post-quantum TLS downgrade behaviour: Postfix, Exim, OpenSMTPD, Stalwart, Haraka, Dovecot. Being listed here does not imply a finding.

### Contact

[hello@handshakelab.cc](mailto:hello@handshakelab.cc) · [handshakelab.cc](https://handshakelab.cc) · [security.txt](https://handshakelab.cc/.well-known/security.txt) · [support the lab](https://buymeacoffee.com/handshakelab)

<sub>Last updated: 2026-12-12</sub>
