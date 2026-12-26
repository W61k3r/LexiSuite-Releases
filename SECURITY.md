# Security Policy

LexiSuite is built to **refuse what cannot be proven safe, and to prove the refusals.** Every layer checks its inputs
and fails closed. This page states how to report a security issue, which version is covered, the threats LexiSuite is
built against, and how it keeps its attack surface small.

Figures on this page are for version `5b5d65a` (Testing Image 32, December 24, 2026).

## Reporting a vulnerability

Report privately. Do not open a public issue, discussion or pull request for a security problem.

1. Open the **Security** tab of this repository and choose **Report a vulnerability**. The report is visible only to
   you and the maintainer.
2. Include the version id of the image (eight hex digits, shown on the Panel's status page and in the file name), the
   component (Panel, LexiEngine, LexiAgent, LexiOS, LexiKernel, installer), the hardware, and the steps that show the
   problem.
3. Add what an attacker gains and what access the attacker needs first (network, a signed-in role, the machine's
   console, the disk).

Reports are answered in the same private thread. A confirmed issue is corrected in a new image, and the reporter is
credited in the advisory unless they ask to stay unnamed. Please keep the details private until that image is published.

Good-faith research is welcome: testing your own installation, with your own accounts and data, without degrading a
service others depend on.

## Covered version

One release is current at any time: the newest Testing Image on the
[releases page](https://github.com/W61k3r/LexiSuite-Releases/releases). Security corrections ship as a new image.
Verify every download against the published SHA-256 before writing it to a drive.

## Threat posture

LexiSuite runs models, agents and an operating system on hardware its owner controls. It is designed against these
adversaries:

| Adversary | What stops them |
|---|---|
| **A sender on the network** | The firewall is verified by PID 1 at boot, and the boot fails closed without it. The Panel is served over TLS 1.3; sign-in and setup-code guessing are slowed per address and per network; first-boot enrollment from another computer needs the setup code shown on the machine's own console. |
| **A signed-in user reaching beyond their role** | One permission function decides every Panel page, form and guided-task step. Access is by roles and scoped, expiring API keys. Mutating requests are origin-checked, rate-limited and audit-logged. |
| **A hostile model file, prompt or tool result** | Model and request parsing is bounded. Verified-only admission rejects a model whose hash does not match. Text that tools return is contained as data, and a model's answer is never an authorization. |
| **An agent acting beyond its brief** | One gate decides every LexiAgent tool call; a project's settings can only narrow the person's rules; approvals are typed by a person. Commands run in a kernel-enforced sandbox that reaches the network only through a proxy and ends with the session. Secrets are removed before the model sees them. Every action lands in an append-only chained record a reader can verify. |
| **Tampering with the image, an update or the boot chain** | The Secure Boot chain is signed with the LexiSuite development certificate; tampered kernels and rollback files are refused; LexiKernel keeps its own anti-rollback state in firmware. Updates carry signed manifests with rollback protection. Executables are admitted only from the verified image. |
| **A hostile or unknown device** | An IOMMU is required: network drivers refuse to bind without isolated DMA. Unknown hardware revisions are refused, not guessed at. |
| **An adversary who records traffic today to break it later** | Every signature is doubled across two families and both must verify. Key exchange in LexiSuite's own TLS 1.3 and in LexiOS's SSH combines unrelated methods with a pre-shared secret. Vault keys are wrapped so that one broken algorithm opens nothing. |

A security refusal stops the one action it concerns. It does not end the session or take the machine out of its
owner's hands.

## Surface reduction

Less code that can be reached means less that can be attacked. LexiSuite reduces its surface in these ways:

- **One language, memory safe by default.** 796 of 944 crate roots forbid `unsafe` outright and 30 more deny it.
  `unsafe` is confined to 293 of 8,345 Rust files: drivers, the kernel's hardware paths, the VM host's system-call
  wrapper and FFI boundaries.
- **Its own source, end to end.** The shipped programs are built from LexiSuite's own crates: the engine, the Panel,
  the agent, the operating system tools, its TLS 1.3 and SSH, and the cryptography.
- **Closed by default.** The firewall is verified by PID 1 at boot, and the boot fails closed without it.
- **Least authority.** Roles and scoped keys for people; an allow-list for every agent tool and every hardware pin
  (GPIO, I2C, SPI, serial, PWM).
- **Verified inputs only.** Signed images, signed updates, hashed models, pinned certificates for an engine on
  another machine.
- **Secrets stay out of reach.** Passwords are hashed with scrypt; the password vault is sealed; an engine's key
  travels in a private file, never on a command line; debug kits never collect credentials.
- **Cryptography that does not rest on one problem.** LexiSuite's own Rust implementations of ML-KEM (FIPS 203),
  ML-DSA (FIPS 204), SLH-DSA (FIPS 205), LMS with HSS (SP 800-208) and SHA-3, every parameter set checked against the
  official test files. The release gate refuses any new use of RSA or a curve alone.
- **Refusals are tested.** About 7,300 of the 34,614 test functions are named for a refusal, a rejection, tampering,
  bounds, forgery or invalid input.

## The operator's part

- Verify the SHA-256 of every image, and compare the certificate fingerprint on the console with the browser's
  before the first sign-in.
- Complete first-boot setup on a trusted network and choose separate strong credentials for root and for the Panel
  administrator.
- Review **Access** regularly: roles, token scopes and expiry. Revoke what is unused.
- Turn on verified-only model admission where tamper assurance matters.
- Keep backups on separate media, and install each new image when it is published.

More detail: [Security](https://github.com/W61k3r/LexiSuite-Releases/wiki/Security) and
[Secure Boot](https://github.com/W61k3r/LexiSuite-Releases/wiki/Secure-Boot) in the wiki.
