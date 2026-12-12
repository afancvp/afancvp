<a href="https://handshakelab.cc"><img src="assets/header.svg" width="100%" alt="Handshake Lab. Independent security research. I break software on purpose. Then I tell the people who can fix it."></a>

<p align="center">
  <a href="https://handshakelab.cc/research/"><code>./research</code></a>&nbsp;&nbsp;
  <a href="https://handshakelab.cc/#work"><code>./work</code></a>&nbsp;&nbsp;
  <a href="https://handshakelab.cc/#rules"><code>./rules</code></a>&nbsp;&nbsp;
  <a href="mailto:hello@handshakelab.cc"><code>./contact</code></a>
</p>

### `$ whoami`

I run Handshake Lab alone. There is no name here, on purpose. The work should stand on its evidence, not on who signed it.

I read the code that decides how software negotiates encryption, reproduce what I find between systems I built myself, and report it privately before anything is published.

<img src="assets/modules.svg" width="100%" alt="Loaded modules. code_audit: reading the paths that choose a key exchange, drop TLS or fall back, until every way out is written down. lab_reproduction: sender and receiver built from source on an isolated network, with a packet capture between them. disclosure: a private report with evidence and a minimal patch, an embargo, and a write-up only after the fix is out.">

### `$ ls -la ~/ops`

| | operation | status | what |
|:--|:--|:--|:--|
| `0x01` | [**post_quantum_mail_security**](https://handshakelab.cc/research/) | `in progress` | Finding the places where a mail server that should use post-quantum key exchange quietly falls back to something weaker. |
| `0x02` | [**the_reproduction_lab**](https://handshakelab.cc/research/method/) | `active` | Mail servers and TLS libraries built from pinned source versions, wired together on a network that reaches nothing else. |
| `0x03` | [**patches_upstream**](https://handshakelab.cc/research/disclosure/) | `ongoing` | Each confirmed issue goes to its maintainers with a small patch and the runs that show it works. The fix matters more than the finding. |

### `$ cat ~/research/README`

Internet scans show which mail servers fall back from post-quantum key exchange. They do not show why.

<img src="assets/handshake.svg" width="100%" alt="Illustration of a silent downgrade. Policy: prefer X25519MLKEM768, allow x25519. The client offers both groups with an x25519 key share. The server answers with x25519, sends no HelloRetryRequest and logs nothing. Result: negotiated x25519, expected X25519MLKEM768.">

<img src="assets/rules.svg" width="100%" alt="Rules of engagement. Never touch a system I do not own or have written permission to test. Never publish a finding before the maintainer has had time to fix it. Never ship a weaponised exploit. Always reproduce it in the lab, with a packet capture, before calling it real. Always report privately first, and credit the people who fix it.">

### `$ git log --oneline`

```text
2026-12  first target audited   write-up held until the maintainers have had time to fix it
2026-12  lab built              isolated network, pinned builds, packet capture on every run
```

<a href="mailto:hello@handshakelab.cc"><img src="assets/footer.svg" width="100%" alt="Open a channel: hello@handshakelab.cc. Plain email, no forms, no tracking."></a>

<p align="center">
  <a href="mailto:hello@handshakelab.cc">hello@handshakelab.cc</a> ·
  <a href="https://handshakelab.cc/.well-known/security.txt">security.txt</a> ·
  <a href="https://handshakelab.cc">handshakelab.cc</a> ·
  <a href="https://buymeacoffee.com/handshakelab">support the lab</a>
</p>
